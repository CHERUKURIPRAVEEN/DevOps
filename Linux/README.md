## LINUX
#### Linux OS in brief
* Linux is a family of open-source operating systems that are widely used in various environments, from personal computers to servers and embedded systems. 
It's based on the Unix operating system and shares many of its characteristics.

#### Key Features of Linux:

* **Open Source**: This means the source code is freely available, allowing developers to modify and distribute it.
* **Stability**: Linux is known for its reliability and stability, often used in critical infrastructure.
* **Security**: Due to its open-source nature, a large community of developers contributes to its security, identifying and patching vulnerabilities quickly.
* **Customization**: Linux can be highly customized to suit specific needs, making it versatile for various applications.
* **Community-Driven**: A large and active community of users and developers supports Linux, providing resources, documentation, and assistance.

#### Common Linux Distributions:

* **Ubuntu**: One of the most popular distributions, known for its user-friendly interface and extensive software support.
* **Debian**: A stable and reliable distribution often used as a base for other distributions.
* **Fedora**: A cutting-edge distribution that incorporates the latest technologies and features.
* **CentOS**: A community-supported version of Red Hat Enterprise Linux, often used in enterprise environments.
* **Arch Linux**: A highly customizable distribution that requires manual configuration, making it suitable for advanced users.

#### Why Choose Linux?

* **Cost-Effective**: Linux is free and open-source, reducing software costs.
* **Flexibility**: It can be adapted to various hardware and software configurations.
* **Security**: Its open-source nature and active community contribute to its security.
* **Reliability**: Linux is known for its stability and uptime.
* **Versatility**: It can be used for a wide range of tasks, from personal computing to server administration.
* In conclusion, Linux is a powerful and versatile operating system that offers numerous benefits, making it a popular choice for individuals and organizations alike.
  Its open-source nature, stability, security, and customization options make it a compelling alternative to proprietary operating systems like Windows and macOS.


## How to connect linux machine

#### Using `config` file
Here Create config file in user .ssh directory.
After that add below commands.

```
Host <YourRefNmae>
    HostName <IP ADREESS>
    Port 22
    User <User Name>
    IdentityFile  ~/.ssh/id_rsa
    IdentitiesOnly yes 
```

Connect using private key
```
ssh <YourRefNmae>
```
