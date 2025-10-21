Vagrant.configure("2") do |config|

    config.hostmanager.enabled = true
    config.hostmanager.manage_host = true
    
    config.vm.define "ansible-control" do |vm|
        vm.vm.box = "generic/ubuntu2204"
        vm.vm.hostname = "ansible-control"
        
        vm.vm.synced_folder ".", "/vagrant", type: "nfs",  nfs_udp: false, nfs_version: 4

        vm.vm.provider :libvirt do |vb|
            vb.cpus=6
            vb.memory=8000
            vb.default_prefix=""
        end
    end
    config.vm.define "db01" do |vm|
        vm.vm.box = "generic/ubuntu2204"
        vm.vm.hostname = "db01"
        
        vm.vm.provider :libvirt do |vb|
            vb.cpus=2
            vb.memory=2000
            vb.default_prefix=""
        end
    end
    config.vm.define "web01" do |vm|
        vm.vm.box = "generic/ubuntu2204"
        vm.vm.hostname = "web01"
        
        vm.vm.provider :libvirt do |vb|
            vb.cpus=2
            vb.memory=2000
            vb.default_prefix=""
        end
    end
    config.vm.define "web02" do |vm|
        vm.vm.box = "generic/ubuntu2204"
        vm.vm.hostname = "web02"
        
        vm.vm.provider :libvirt do |vb|
            vb.cpus=2
            vb.memory=2000
            vb.default_prefix=""
        end
    end
    config.vm.define "loadbalancer" do |vm|
        vm.vm.box = "generic/ubuntu2204"
        vm.vm.hostname = "loadbalancer"
        
        vm.vm.provider :libvirt do |vb|
            vb.cpus=2
            vb.memory=2000
            vb.default_prefix=""
        end
    end
end