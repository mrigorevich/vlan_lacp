# -*- mode: ruby -*-
# vi: set ft=ruby :

MACHINES = {
  :ansible => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "ansible",
        :net => [
          { :ip => "192.168.56.10", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" }
                ]
  },
  :inetRouter => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "inetRouter",
        :net => [
          { :ip => "192.168.56.20", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :adapter => 3, :auto_config => false, :virtualbox__intnet => "router-net" },
          { :adapter => 4, :auto_config => false, :virtualbox__intnet => "router-net" }
                ]
  },
  :centralRouter => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "centralRouter",
        :net => [
          { :ip => "192.168.56.21", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :adapter => 3, :auto_config => false, :virtualbox__intnet => "router-net" },
          { :adapter => 4, :auto_config => false, :virtualbox__intnet => "router-net" },
          { :ip => "192.168.255.9", :adapter => 5, :netmask => "255.255.255.252", :virtualbox__intnet => "office1-central"}
                ]
  },
  :office1Router => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "office1Router",
        :net => [
          { :ip => "192.168.56.22", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :adapter => 3, :auto_config => false, :virtualbox__intnet => "vlan1" },
		  { :ip => "192.168.255.10", :adapter => 4, :netmask => "255.255.255.252", :virtualbox__intnet => "office1-central"}
                ]
  },
  :testClient1 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "testClient1",
        :net => [
          { :ip => "192.168.56.23", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
		  { :adapter => 3, :auto_config => false, :virtualbox__intnet => "testLAN" }
                ]
  },
  :testServer1 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "testServer1",
        :net => [
          { :ip => "192.168.56.24", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
		  { :adapter => 3, :auto_config => false, :virtualbox__intnet => "testLAN" }
                ]
  },
  :testClient2 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "testClient2",
        :net => [
          { :ip => "192.168.56.25", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
		  { :adapter => 3, :auto_config => false, :virtualbox__intnet => "testLAN" }
                ]
  },
  :testServer2 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "testServer2",
        :net => [
          { :ip => "192.168.56.26", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
		  { :adapter => 3, :auto_config => false, :virtualbox__intnet => "testLAN" }
                ]
  },

}
Vagrant.configure(2) do |config|
  config.vm.box_check_update = false
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
      box.vm.hostname = boxconfig[:vm_name]
      box.vm.synced_folder "./shared", "/home/vagrant/shared", # пробрасываем в ВМ каталог с хоста
          owner: "vagrant", 
          group: "vagrant"
      box.vm.provider "virtualbox" do |v|
        v.memory = 512
        v.cpus = 1
       end
	  if boxconfig[:vm_name] == "ansible"
        box.vm.provision "shell", inline: <<-SHELL
          apt-get update
          apt-get install -y software-properties-common
          add-apt-repository --yes --update ppa:ansible/ansible
          apt-get install -y ansible openssh-client git
        SHELL
      end
      boxconfig[:net].each do |ipconf|
		box.vm.network("private_network", **ipconf)
      end

      if boxconfig.key?(:public)
        box.vm.network "public_network", boxconfig[:public]
      end
		box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
      SHELL
    end
  end

end
