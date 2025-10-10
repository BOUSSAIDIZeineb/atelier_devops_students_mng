Vagrant.configure("2") do |test1|
  # Use Ubuntu 22.04 as base image
  test1.vm.box = "bento/ubuntu-22.04"
  test1.vm.boot_timeout = 600

  # test NODE
  test1.vm.define "test1" do |test1|
    test1.vm.hostname = "test1"

    # Network
    test1.vm.network "private_network", ip: "192.168.56.11"

    # ➡️ Port forwarding Jenkins (guest 8080 → host 8080)
    test1.vm.network "forwarded_port", guest: 8080, host: 8080, auto_correct: true

    # Resources
    test1.vm.provider "virtualbox" do |vb|
      vb.memory = 4096
      vb.cpus = 2
    end
  end
end
