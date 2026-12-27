
Vagrant.configure("2") do |config|

  # Ubuntu 22.04 for both machines
  config.vm.box = "ubuntu/jammy64"

  # KUBERNETES MASTER
  config.vm.define "master" do |master|

    master.vm.hostname = "k8s-master"
    master.vm.network "private_network", ip: "192.168.56.10"

    master.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-master"
      vb.memory = 6144
      vb.cpus = 2
    end

  end

  # KUBERNETES WORKER
  config.vm.define "worker" do |worker|

    worker.vm.hostname = "k8s-worker"
    worker.vm.network "private_network", ip: "192.168.56.11"

    worker.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-worker"
      vb.memory = 3072
      vb.cpus = 2
    end

  end

end
