Vagrant.configure("2") do |config|

  # ─── Servidor 1: UFW / Firewall (192.168.50.3) ───────────────────────────
  config.vm.define "servidor1" do |s1|
    s1.vm.box = "ubuntu/focal64"
    s1.vm.hostname = "servidor1-ufw"
    s1.vm.network "private_network", ip: "192.168.50.3"

    s1.vm.provider "virtualbox" do |vb|
      vb.name   = "Servidor1-UFW"
      vb.memory = 1024
      vb.cpus   = 1
    end
  end

  # ─── Servidor 2: vsftpd / FTPS (192.168.50.2) ────────────────────────────
  config.vm.define "servidor2" do |s2|
    s2.vm.box = "ubuntu/focal64"
    s2.vm.hostname = "servidor2-ftps"
    s2.vm.network "private_network", ip: "192.168.50.2"

    s2.vm.provider "virtualbox" do |vb|
      vb.name   = "Servidor2-FTPS"
      vb.memory = 1024
      vb.cpus   = 1
    end
  end

  # ─── Cliente Linux (192.168.50.10) ────────────────────────────────────────
  config.vm.define "cliente" do |cl|
    cl.vm.box = "ubuntu/focal64"
    cl.vm.hostname = "cliente-linux"
    cl.vm.network "private_network", ip: "192.168.50.10"

    cl.vm.provider "virtualbox" do |vb|
      vb.name   = "Cliente-Linux"
      vb.memory = 512
      vb.cpus   = 1
    end
  end

end