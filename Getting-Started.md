####Install VirtualBox and Vagrant
> [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 

> [Vagrant](http://www.vagrantup.com/downloads.html)
  
####Clone the PTero Github repo
The top-level repo contains submodules for each of the PTero services, common library code, and the perl SDK.
> ```
git clone https://github.com/vectis/ptero.git
cd ptero;
```
 
####Launch the virtual machine
The `VagrantFile` in the base of the repo will launch a virtual machine that clones ptero and initializes the submodules.  In addition to the PTero code, it will have installed all the debian packages PTero needs.  Finally, the `VagrantFile` launches a full set of PTero services as well as the backing services they rely on. 
> ```
vagrant up
```

The VM is assigned the ip address `192.168.20.20` and the PTero services have been bound to the following ports:
>  * workflow - 7000
>  * shell-command - 5000
>  * petri - 6000

So to submit a workflow you would `POST` to `http://192.168.20.20:7000/v1/workflows`.

You're now ready to run the tests, [here's how](https://github.com/vectis/ptero/wiki/Running-Tests).  If you want to have the tests run automatically, specify `RUN_TESTS=1` when you run `vagrant up`.
>```
RUN_TESTS=1 vagrant up
```

Once the tests have been run, the services contain test data, so you can look explore the APIs.  From the host machine for example (assuming you have access to curl on your host machine):
>```
curl http://192.168.20.20:7000/v1/workflows/17
```

To explore the API from within the VM, first ssh into the VM using `vagrant ssh` and then (curl is always available from within the VM):
>```
curl http://localhost:7000/v1/workflows/17
```