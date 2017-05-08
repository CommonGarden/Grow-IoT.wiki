### Setting up an instance on Meteor Galaxy

You can easily host **your own** Grow-IoT instance on [Meteor Galaxy](https://galaxy.meteor.com/). See the Meteor Galaxy website for instructions on hosting a new meteor application.

See [instructions in Grow.js for securely connecting devices to the instance](https://github.com/CommonGarden/grow.js).

# AWS

To deploy on AWS, launch an Ubuntu instance of appropriate size and edit the security group's inbound rules so that traffic is allowed on ports `80` and `443`. Additionally, if you want to have another instance running InfluxDB (or want to connect to their cloud offerings), be sure to open up port `8086`.

The install meteor, clone the repo, enter the new directory, and install dependencies:
```bash
curl https://install.meteor.com/ | sh
git clone https://github.com/CommonGarden/Grow-IoT
cd Grow-IoT
meteor npm install
```



