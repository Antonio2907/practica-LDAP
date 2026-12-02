Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "dns" do |m|
    m.vm.hostname = "dns.antonio.test"
    m.vm.network "private_network", ip: "192.168.57.5"
    m.vm.provision "shell", inline: "echo 'Provisión dns pendiente'"
  end

  config.vm.define "negocio" do |m|
    m.vm.hostname = "negocio.antonio.test"
    m.vm.network "private_network", ip: "192.168.57.7"
    m.vm.provision "shell", inline: "echo 'Provisión negocio pendiente'"
  end

  config.vm.define "ldap" do |m|
    m.vm.hostname = "ldap.antonio.test"
    m.vm.network "private_network", ip: "192.168.57.8"
    m.vm.provision "shell", inline: "echo 'Provisión ldap pendiente'"
  end
end