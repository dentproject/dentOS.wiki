# Abstract
The purpose of this document is to illustrate the steps involved to install DENT on a virtual machine manager

# Materials Needed
* virtual machine manager running on blackfoot server (amd64)
* onie recovery iso
For instructions on how do download the ONIE source code and build an ONIE iso image (referred here in this document as onie-recovery-x86_64-kvm_x86_64-r0.iso), refer to
** https://opencomputeproject.github.io/onie/download/index.html  
* Dent Image
** https://repos.refinery.dev/service/rest/repository/browse/dent/releases/org/dent/3.1/ 

# Instructions
<p> 
  1. create the new vm with name and local install
</p>

![create the new vm with name and local install](https://github.com/dentproject/dentOS/assets/59847260/f3a1dd14-1290-436d-a4ff-5314b6624b66 "title")

<p> 
  2. use the onie recovery iso to load it up
</p>

![2 use the onie recovery iso to load it up](https://github.com/dentproject/dentOS/assets/59847260/5ed226be-cd12-477e-bf55-fefe72d95b4a)

<p>
  3. assign enough resources to the VM
</p>

![3 assign enough resources to the VM](https://github.com/dentproject/dentOS/assets/59847260/c2c612e6-16ae-4949-af31-65390a62ce36)

<p>
  4. create a VM with at least 30 G space
</p>

![4 create a VM with at least 30 G space](https://github.com/dentproject/dentOS/assets/59847260/7c28dba7-82a5-4ef5-a099-d85ce1b52039)

<p>
  5. select customize config b4 install and click finish
</p>

![5 select customize config b4 install and click finish](https://github.com/dentproject/dentOS/assets/59847260/de1e0aec-8c7d-478a-9f1d-8943bc95ef71)

<p>
  6. remove the default console and then click Add-hardware
</p>

![6 remove the default console and then click Add-hardware](https://github.com/dentproject/dentOS/assets/59847260/8946be1c-8f54-4c6d-9bac-dd9d1505b9f7)

<p>
  7. create an serial console with tcp and telnet and port 40031 click finish
</p>

![7 create an serial console with tcp and telnet and port 40031 click finish](https://github.com/dentproject/dentOS/assets/59847260/f79dc889-e3d4-4a58-bf23-1d68ff474b45)

<p>
  8. will create the disk for use
</p>

![8 will create the disk for use](https://github.com/dentproject/dentOS/assets/59847260/6265d0c5-faa3-4fae-bbb3-54c5dc3943ee)

<p>
  9 start the vm and login to the console using telnet localhost 40031 and it will be in onie recovery now force off the virtual machine
</p>

![9 start the vm and login](https://github.com/dentproject/dentOS/assets/59847260/943e1dc7-4aaf-4adc-9c0a-b95f2e9ec242)

<p>
  10 <VMM window> set the boot order to boot from first HD then CDROM
</p>

![10 set the boot order](https://github.com/dentproject/dentOS/assets/59847260/a53e5f3f-63d6-439b-a996-1cb01d3f69d5)

<p>
  11 change the disk type to SATA (onie wants this)
</p>

![11 change the disk type to SATA (onie wants this)](https://github.com/dentproject/dentOS/assets/59847260/320dabf2-42ca-4c24-906d-8738656c7beb)

<p>
  12 Re-mount the onie recovery iso on the cdrom
</p>

![12 Re-mount the onie recovery iso on the cdrom](https://github.com/dentproject/dentOS/assets/59847260/74132b8b-c742-4fa8-a0ba-efba137e8fdd)

<p>
  12+1 start the VM after it comes up and select “embed ONIE” from telnet console, if the prompt does not show then reboot from the onie recovery prompt
</p>

![12+1 start the VM](https://github.com/dentproject/dentOS/assets/59847260/1bf40a8b-9f4f-469f-841b-4387029b1df7)


<p>
  14 then reboot the onie once it installs onie on the HDD
</p>

![14 then reboot the onie once it installs onie on the HDD](https://github.com/dentproject/dentOS/assets/59847260/5cc19430-39ae-452a-bc06-19fa497a8a0e)

<p>
  15 now select “Install OS“
</p>

![15 now select Install OS](https://github.com/dentproject/dentOS/assets/59847260/34a68361-3e3f-442a-8142-288229abe042)

<p>
  16 run “onie-stop” to stop the discovery then install the OS using “onie-nos-install http://172.26.140.67/dentos/onie-installer-amd64
</p>

![16 install the OS using onie-nos-install](https://github.com/dentproject/dentOS/assets/59847260/6208162d-8143-4636-8e08-6cc3b531b022)

<p>
  17 Once installation is done, the OS will give the DENT login prompt
</p>

![17 Once installation is done, the OS will give the DENT login prompt](https://github.com/dentproject/dentOS/assets/59847260/d68ff18a-f08c-48b2-8d5a-37c1bb56be9b)

<p>
  18 DENT is now installed on this VM
</p>

![18 DENT is now installed on this VM](https://github.com/dentproject/dentOS/assets/59847260/12fa0774-c967-4155-a2bc-7dc9437fcc41)
