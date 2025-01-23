This project is intend to work in an emulation platform based on QEMU. In this wiki I will go through the steps to set the environment up and use.

# Preparations

## Dependencies

- QEMU. The latest version of QEMU should be used. If the custom devices are used, then you need to compile the fork at https://github.com/rafaelsamenezes/qemu
- A Linux host. I use Ubuntu server 24.04.

## Preparing the VM

Create a new virtual machine with an Ubuntu server on it, for that:

1. Download the ubuntu server image. Save it as ubuntu-install.iso
2. Use qemu-img to create a new disk of at least 40GB. Save it as ubuntu.cow
3. Run `qemu-system-x86_64 -m 4G -enable-kvm -cdrom ./ubuntu-install.iso -drive file=ubuntu.cow,format=qcow2 -boot order=d -netdev user,id=mynet0,hostfwd=tcp::2222-:22 -device e1000,netdev=mynet0`
4. You can then proceed to ssh localhost at port 2222 and do the installation as normal

# Running the VM

## Booting the machine

Similarly to the installation, we also use qemu to boot up the machine:

`qemu-system-x86_64 -m 4G -enable-kvm -drive file=ubuntu.cow,format=qcow2 -netdev user,id=mynet0,hostfwd=tcp::2222-:22 -device e1000,netdev=mynet0 -monitor stdio -smp cores=4`

Some values may be changing according to your environment, feel free to increase/decrease any of them:

- `-m 4G`: Reserves 4GB of RAM to the machine.
- `-monitor stdio`: Attach QEMU monitor into the command-line. 
- `-smp cores=4`: Reserves 4 cores to the machine.

Additionally, if you are an Emacs user you may benefit from using *comint-mode*. 

```emacs-lisp
(defun start-qemu-session () (interactive)
         (let ((buffer-name "*QEMU-Monitor*")
               (run-command "qemu-system-x86_64 -m 4G -enable-kvm -drive file=~/VMs/ubuntu.cow,format=qcow2 -netdev user,id=mynet0,hostfwd=tcp::2222-:22 -device e1000,netdev=mynet0 -monitor stdio -smp cores=4 -display none"))
           (async-shell-command run-command buffer-name)
           (with-current-buffer buffer-name
             (comint-mode))))
```

## Snapshots

Sometimes it may be worth to create snapshots with a specific configuration in place. One way is to copy the `ubuntu.cow` file. However, it may be simpler to just create snapshots of the file.

- To list the snapshots: `qemu-img snapshot -l <file>`
- To create a snapshot: `qemu-img snapshot -c snapshot-name <file>`
- To restore a snapshot: `qemu-img snapshot -a snapshot-name <file>`

# Running custom modules

For the environment, we would like to be able to custom kernels or load modules. In this section we will be going through the steps for that. All commands are to be applied *inside the VM*


## Custom Linux

*Warning: using a custom kernel is very error-prone. I strongly recommend creating a snapshot before attempting it* 

If you want to use a custom kernel, first download the linux kernel. Any linux > 6 should be fine. You can download it from kernel.org or use my mirror: https://github.com/rafaelsamenezes/linux

1. Install the dependencies: `sudo apt install build-essential libncurses-dev bison flex libssl-dev libelf-dev bc`
2. Download and extract the kernel.
3. Inside the extracted kernel folder, you need to copy the current kernel configuration into it. `cp /boot/config-$(uname -r) .config`
4. Configure the kernel using `make menuconfig`
5. In ubuntu, the default config might add certificates check. Those can be disabled by: `scripts/config --disable SYSTEM_TRUSTED_KEYS` followed by `scripts/config --disable SYSTEM_REVOCATION_KEYS`
6. We can then build it: `make -j$(nproc)` followed by `sudo make modules_install`
7. Finally: `sudo make install`
8. Reboot

## Custom modules

This path is more straightforward and is not as risky as the custom linux.

- Install the dependencies: `apt install linux-headers-$(uname -r) build-essential`
- Go to any of the custom devices from this repo (such as edu), and do `make`

Running `make` should result in the file `edu.ko`. The KO stands for **kernel object** and is an
ELF binary. The module can be attached at runtime with `insmod edu.ko` and removed with
`rmmod edu.ko`. To list all loaded modules `lsmod`. Finally, to see the `printk` messages we use
the `dmesg` command.

Note: See EDU section if your device also contains private data.

## Using QEMU to customize the hardware:

### Multifunction devices
### ROM expansion

# Creating custom devices (EDU example)

The QEMU platform allows the creation of custom emulated hardware. This hardware needs modules in order to work in Linux.

## Device characteristics

The device [[https://github.com/qemu/qemu/blob/master/hw/misc/edu.c][EDU]] is used for educational purposes on how to develop a Linux
PCI driver. It can be enabled through hot-plug `device_add edu` or at launch `-device
edu[,dma_mask=mask]`.  Characteristics:

### Characteristics
- PCI ID: 1234:11e8. The vendor 1234 is the default for qemu and the
  11e8 code comes from COMBO6 cards.
- Region 0: I/O memory. 1 MB in size.

### MMIO area spec

Only `size==4` access are allowed for addresses `<0x80`. For the rest `size==4 || size==8`

### 0x00 (RO)
Identification. Returns `0xRRrr00edu` where `RR` is major and `rr` is minor

### 0x04 (RW)
Liveness check. Reassigns the stored value `x` to `~x`. This is fully
atomic since this happens internally in QEMU

### 0x08 (RW)
Factorial computation. Reassigns the value stored to the factorial computation (once the
status register is cleared)

### 0x20 (RW)
 Status register. Bitwise OR of:
 - 0x01 (computing factorial)
 - 0x80 (raise an interrupt 0x01 once finished) 
 
### 0x24 (RW)
Interrupt status register (contains the value of the interrupt)

### 0x60 (WO)
Raise an interrupt
### 0x64 (WO)
Interrupt acknowledge. Clear an interrupt

### 0x80 (RW)
 DMA source address
 
### 0x88 (RW)
DMA destination address

### 0x90 (RW)
DMA transfer count

### 0x98 (RW)
DMA command register. Bitwise OR of:
- 0x01 (start transfer)
- 0x02 (direction, 0 for RAM to EDU, 1 for EDU to RAM)
- 0x04 (IRQ 0x100 when finished)
  
### IRQ controller

The device supports INTx (default) and MSI interrupts.

### DMA controller

The device has a 4kb buffer at offset 0x40000 that can be used.

## EDU driver

### Skeleton
Let's start from a minimal working example of a Kernel module (called `edu.c`) which can be loader and
removed at any time.

```c
  #include <linux/module.h>   // Needed for all modules
  #include <linux/kernel.h>   // Needed for KERN_INFO
  #include <linux/init.h>     // Needed for macros like __init and __exit

  // Module metadata
  MODULE_LICENSE("GPL");            
  MODULE_AUTHOR("Rafael Sá Menezes");       
  MODULE_DESCRIPTION("EDU device driver");
  MODULE_VERSION("1.0");            

  static int __init edu_module_init(void)
  {
    pr_info("[EDU] initializing");
    return 0; // 0 indicates successful initialization
  }

  static void __exit edu_module_exit(void)
  {
    pr_info("[EDU] exiting");
  }

  // Register the initialization and cleanup functions
  module_init(edu_module_init);
  module_exit(edu_module_exit);
```

To compile, the following Makefile can be used:

```Makefile
obj-m += edu.o

all:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

Running `dmesg` after loading this module should result in:

```
[  802.512290] [EDU] initializing
[  816.086364] [EDU] exiting
```

### Registering the device

In order to associate a device to our driver we need to register it. For PCI devices we can use `lspci -vv` to see a list of devices and which drivers they are using. For the ethernet controller attached, we can see that the driver `e1000` was selected.

```
00:03.0 Ethernet controller: Intel Corporation 82540EM Gigabit Ethernet Controller (rev 03)
        Subsystem: Red Hat, Inc. QEMU Virtual Machine
        Physical Slot: 3
        Control: I/O+ Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR+ FastB2B- DisINTx-
        Status: Cap- 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0
        Interrupt: pin A routed to IRQ 11
        Region 0: Memory at febc0000 (32-bit, non-prefetchable) [size=128K]
        Region 1: I/O ports at c000 [size=64]
        Expansion ROM at feb80000 [disabled] [size=256K]
        Kernel driver in use: e1000
        Kernel modules: e1000
```


The first step is to register EDU as a PCI device. This will allow Linux to abstract and automate a lot of the configuration. To register a PCI driver we need to invoke `pci_register_driver` and `pci_unregister_driver`. This requires the following structure to be given as an argument:

```c
    struct pci_driver {
      const char              *name;
      const struct pci_device_id *id_table;
      int (*probe)(struct pci_dev *dev, const struct pci_device_id *id);
      void (*remove)(struct pci_dev *dev);
      int (*suspend)(struct pci_dev *dev, pm_message_t state);
      int (*resume)(struct pci_dev *dev);
      void (*shutdown)(struct pci_dev *dev);
      int (*sriov_configure)(struct pci_dev *dev, int num_vfs);
      int (*sriov_set_msix_vec_count)(struct pci_dev *vf, int msix_vec_count);
      u32 (*sriov_get_vf_total_msix)(struct pci_dev *pf);
      const struct pci_error_handlers *err_handler;
      const struct attribute_group **groups;
      const struct attribute_group **dev_groups;
      struct device_driver    driver;
      struct pci_dynids       dynids;
      bool driver_managed_dma;
  };
```

Not all elements need to be initialized, and for our purposes we only need to define: `name,
id_table, probe, remove`.  Where:
- Name: Its just the identifier for the driver
- ID Table: The identifier features of the driver (e.g., id) so that Linux knows which device to
  probe
- Probe: The function to initialize the device
- Remove: The function to clear the device

  Also we need construct the ID table, which contains the identification of the devices. Note that all magic numbers come from the device specification.

```c
  #include <linux/pci.h>
  #define EDU_VENDOR_ID 0x1234
  #define EDU_DEVICE_ID 0x11e8

  static const struct pci_device_id edu_tbl[] = {
    {
        PCI_DEVICE(EDU_VENDOR_ID, EDU_DEVICE_ID),
    },
    {
        0,
    }};
```

There are other parameters that could be set, but they seem for corner cases. Most of time this ought be enough. We can then finally create our PCI driver.

```c
  #define EDU_NAME "edu"
  static void edu_remove(struct pci_dev *pdev) {
      pr_info("removing\n");
    }

  static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    if (pci_enable_device(pdev) < 0) {
      dev_err(&(pdev->dev), "pci_enable_device\n");
      return 1;
    }    
    return 0;
  }

  static struct pci_driver edu_pci_driver = {.name = EDU_NAME,
                                             .id_table = edu_tbl,
                                             .probe = edu_probe,
                                             .remove = edu_remove};
```

Now we can update the initialization functions to register our device.

```c
  static int __init edu_module_init(void) {
    int err = pci_register_driver(&edu_pci_driver);
    if (!err) {
      return err;
    }
    return 0;
  }

  static void __exit edu_module_exit(void) {
    pci_unregister_driver(&edu_pci_driver);
  }
```

Now loading the module and invoking `lspci -vv` will result in:

```
00:04.0 Unclassified device [00ff]: Device 1234:11e8 (rev 10)
        Subsystem: Red Hat, Inc. Device 1100
        Physical Slot: 4
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 0
        Region 0: Memory at c0000000 (32-bit, non-prefetchable) [disabled] [size=1M]
        Capabilities: <access denied>
        Kernel driver in use: edu
```

### Accessing device information

In order to control the device using an event-driven approach we need a way to hold and access the device information. Most guides will teach this by relying on global variables. However, I want to be able to use multiple devices at the same time. This excludes global variables. First, lets add a structure with the device information.

```c
struct edu_instance {
  int my_value;
  // other vars
};
```

During probing we can then allocate some region to keep the data: `devm_kzalloc`. This function is GPL-ONLY and it releases the memory once the device is removed. Once we allocate that region, we can store and load the information by using `pci_set_drvdata(dev,info)` and `pci_get_drvdata(dev)`.

```c
  static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    struct edu_instance *dev;

    dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
    if (!dev)
      return -ENOMEM;

    pci_set_drvdata(pdev, dev);
    return 0;
  }
```

### MMIO

In order to control the device, the first thing that we need access is the MMIO. First we update the structure to have this value.

```c
struct edu_instance {
  void __iomem *mmio;
};
```

And, during probing we can set the MMIO for the region.

```c
  #define EDU_BAR 0

  // ...
  static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    // ...
    
  if (pci_request_region(pdev, EDU_BAR, "region0")) {
    dev_err(&(pdev->dev), "pci_request_region\n");
    return 1;
  }

  dev->mmio = pci_iomap(pdev, EDU_BAR, pci_resource_len(pdev, EDU_BAR));
    // ...
  }
```

Now we can finally start controlling the device!

### Health Checks

The device has a liveness check that we can use to check whether everything is in order. In order to interact with the MMIO we use the `iowrite` and `ioread` functions. They have multiple versions depending on the number of bits.

```c
  #define EDU_DEVICE_LIVENESS 0x04
  static int health_check(struct pci_dev *pdev) {
  struct edu_instance *dev = pci_get_drvdata(pdev);
  if (!dev) {
    pr_err("Failed to obtain device data\n");
    return -1;
  }

  const u32 edu_check = 0xAB;
  iowrite32(edu_check, dev->mmio + EDU_DEVICE_LIVENESS);
  const u32 edu_res = ioread32(dev->mmio + EDU_DEVICE_LIVENESS);
  pr_debug("[EDU] liveness check %u == %u\n", edu_res, ~edu_check);
  return edu_res != (~edu_check);
}
```

This could be added at the end of the probing phase for checking.

### Factorial

Computing the factorial consists in setting up the register with the value and waiting. For now we will wait by constantly probing the device. There are better methods (IRQ) that will be shown later.

```c
static u32 compute_factorial(struct pci_dev *pdev, u32 value) {
  struct edu_instance *dev = pci_get_drvdata(pdev);
   if (!dev)
    return 0; // We can use this to show error

  iowrite32(value, dev->mmio + EDU_FACTORIAL_VALUE);
  while (ioread32(dev->mmio + EDU_FACTORIAL_STATUS) & 0x01)
    ;

  return ioread32(dev->mmio + EDU_FACTORIAL_VALUE);
}
```

### IRQ (INTx)

The way the factorial is set up right is quite inefficient, we can improve it by using an IRQ. First we need to have a waiting queue and a boolean to be used as a lock.

```c
  struct edu_instance {
    void __iomem *mmio;
    static wait_queue_head_t irq_wait;
    static bool irq_fact_done;
  };
```

The first function we need to define is an IRQ handler

```c
#define EDU_INTERRUPT_STATUS 0x24
#define EDU_INTERRUPT_ACK 0x64
static irqreturn_t edu_irq_handler(int irq, void *dev_data) {
  struct edu_instance *dev = (struct edu_instance *)dev_data;

  u32 irq_status = ioread32(dev->mmio + EDU_INTERRUPT_STATUS);
  // Factorial
  if (irq_status & 1) {
    iowrite32(irq_status, dev->mmio + EDU_INTERRUPT_ACK);
    dev->irq_fact_done = true;
    wake_up_interruptible(&dev->irq_wait);
  }
  return IRQ_HANDLED;
}
```

Then during probing we can intiialize the IRQ with:
```c
  iowrite32(0x80, mmio + EDU_FACTORIAL_STATUS); // Enable IRQ after factorial
  // computation ends
  // IRQ

   init_waitqueue_head(&dev->irq_wait);
   int irq = pci_irq_vector(pdev, 0); // INTx
   if (request_irq(irq, edu_irq_handler, IRQF_SHARED, "edu_irq", pdev)) {
     dev_err(&(pdev->dev), "request_irq error\n");
     goto error;
   }
```

We also need clean the IRQ during removal

```c
  static void edu_remove(struct pci_dev *pdev) {
    // ...
    int irq = pci_irq_vector(pdev, 0);
    free_irq(irq, pdev);
    // ...
  }
```

Then we use the interrupts at the factorial function:

```c
  #define EDU_BAR 0

  // ...
  static u32 compute_factorial(struct pci_dev *pdev, u32 value) {
    // ...
    dev->irq_fact_done = false;
    // .. 
    wait_event_interruptible(dev->irq_wait, dev->irq_fact_done);
    // ...
  }
```

### DMA

The DMA consists in a direct access from a device region into a RAM memory. There are a few caveats though, because of /unknown/ reasons the device can accept addresses up to 28bits (this can be overwritten by =dma_mask= during initialization). Technically it should be able to use anything as long it the address fits in `size==4` or `size==8`. So we need to set this during probing.

```c
  #include <linux/dma-mapping.h>

  #define DMA_MASK 28

  // ...
  static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    // ...
    dma_set_mask_and_coherent(&pdev->dev, DMA_BIT_MASK(DMA_MASK));
    // ...
  }
```

Now the device has a buffer of 4096 bytes. We could allocate the RAM area for DMA on demand or just set one for the full execution. For now lets assume that the ram area is of 1kb and is shared along the execution. Lets add this to our structure:

```c
  struct edu_instance {
    void __iomem *mmio;
    wait_queue_head_t irq_wait;
    bool irq_fact_done;
    dma_addr_t dma_handle;
    void *kernel_buffer;
  };
```

Now we need to allocate and release the memory needed.

```c
  static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    // ...
    dev->kernel_buffer =
      dma_alloc_coherent(&pdev->dev, 4096, &dev->dma_handle, GFP_KERNEL);
      // ...
    }
```

Ok, now we have the EDU buffer that has direct access to the RAM. We can now implement a =transfer= function.

```c
#define EDU_DMA_SRC 0x80
#define EDU_DMA_DST 0x88
#define EDU_DMA_LEN 0x90
#define EDU_DMA_CMD 0x98
#define EDU_DMA_OFFSET 0x40000
static void transfer_dma(struct pci_dev *pdev, u32 offset_edu, u32 offset_ram,
                         u32 length, bool direction) {
  struct edu_instance *dev = pci_get_drvdata(pdev);

  if ((offset_edu + length) >= 4096 || (offset_ram + length) >= 4096)
    return;

  u32 ram_buf = (u32)(dev->kernel_buffer + offset_ram);
  u32 edu_buf = EDU_DMA_OFFSET + offset_edu;

  u32 src = direction ? edu_buf : ram_buf;
  iowrite32(src, dev->mmio + EDU_DMA_SRC);

  u32 dst = direction ? ram_buf : edu_buf;
  iowrite32(dst, dev->mmio + EDU_DMA_DST);

  iowrite32(length, dev->mmio + EDU_DMA_LEN);

  u32 cmd = 0x01 | (direction ? 0x02 : 0);
  iowrite32(cmd, dev->mmio + EDU_DMA_CMD);
  while (ioread32(dev->mmio + EDU_DMA_CMD) & 0x01)
    ;
}
```

We could also make use of an IRQ. But for now lets leave as it is.


### Exposing to user space (char device)

   The device as it is is kinda useless. Lets expose it to the user space! For that we can use a char device. For that we need to implement the following structure:

```c
struct file_operations {
       struct module *owner;
       loff_t (*llseek) (struct file *, loff_t, int);
       ssize_t (*read) (struct file *, char *, size_t, loff_t *);
       ssize_t (*write) (struct file *, const char *, size_t, loff_t *);
       int (*readdir) (struct file *, void *, filldir_t);
       unsigned int (*poll) (struct file *, struct poll_table_struct *);
       int (*ioctl) (struct inode *, struct file *, unsigned int, unsigned long);
       int (*mmap) (struct file *, struct vm_area_struct *);
       int (*open) (struct inode *, struct file *);
       int (*flush) (struct file *);
       int (*release) (struct inode *, struct file *);
       int (*fsync) (struct file *, struct dentry *, int datasync);
       int (*fasync) (int, struct file *, int);
       int (*lock) (struct file *, int, struct file_lock *);
         ssize_t (*readv) (struct file *, const struct iovec *, unsigned long,
          loff_t *);
         ssize_t (*writev) (struct file *, const struct iovec *, unsigned long,
                            loff_t *);
};
```

So for our case we only need the owner for now:

```c
static struct file_operations edu_fops {
  .owned = THIS_MODULE
};
```

Constructing a device will generate a unique number for it. We need that number when removing the device.

```c
struct edu_instance {
  void __iomem *mmio;
  int irq;
  wait_queue_head_t irq_wait;
  bool irq_fact_done;
  dma_addr_t dma_handle;
  char *kernel_buffer;
  int chr_major;
};
```

The device can then be registered using `register_chrdev(0, EDU_NAME, &edu_fops);`. This will result in a code that will be used to unregister as well.

We can then list the device with `cat /proc/devices`. Which we can then use the mknod command to add it to `/dev/edu`

`sudo mknod /dev/edu c 241 0`


# Creating monitors


## Creating tracers
## Linux Runtime verification