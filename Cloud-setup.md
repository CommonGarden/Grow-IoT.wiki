# Meteor Galaxy (Easy)

You can easily host **your own** Grow-IoT instance on [Meteor Galaxy](https://galaxy.meteor.com/). See the Meteor Galaxy website for instructions on hosting a new meteor application.

See [instructions in Grow.js for securely connecting devices to the instance](https://github.com/CommonGarden/grow.js).

# AWS (Advanced)

To deploy on AWS, launch an Ubuntu instance of appropriate size and edit the security group's inbound rules so that traffic is allowed on ports `80` and `443`. Additionally, if you want to have another instance running InfluxDB (or want to connect to their cloud offerings), be sure to open up port `8086`.

Install nvm, node, and meteor, then clone the repo, enter the new directory, and install dependencies:
```bash
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
nvm install 4.8.2
curl https://install.meteor.com/ | sh
git clone https://github.com/CommonGarden/Grow-IoT
cd Grow-IoT
meteor npm install
```

Great! We're not done yet. Now we're going to install and setup [meteor-up](https://github.com/zodern/meteor-up) which we will use for deployments. Do so with:

```bash
npm install -g mup
```

Next we're going to leave the `Grow-IoT` directory and make a new `app-deploy` directory.

```bash
cd ..
mkdir app-deploy && cd app-deploy
mup init
```

`mup init` creates two files, `mup.js` and `settings.json`. We need to edit the first which you can do with `sudo nano mup.js`. You're going to want to customize it to look something like this (minus grow.commongarden.org specific stuff:

```javascript
module.exports = {
  servers: {
    one: {
      // TODO: set host address, username, and authentication method
      host: 'grow.commongarden.org',
      username: 'ubuntu',
      pem: '~/.ssh/Grow-IoT.pem'
      // password: 'server-password'
      // or neither for authenticate from ssh-agent
    }
  },

  meteor: {
    // TODO: change app name and path
    name: 'Grow-IoT',
    path: '~/Grow-IoT',

    servers: {
      one: {},
    },
    volumes: {
      '/images':'/images'
    },
    buildOptions: {
      serverOnly: true,
      server: 'https://grow.commongarden.org'
    },

    env: {
      // TODO: Change to your app's url
      // If you are using ssl, it needs to start with https://
      ROOT_URL: 'https://grow.commongarden.org',
      MONGO_URL: 'mongodb://localhost/meteor',
    },

    docker: {
      // change to 'kadirahq/meteord' if your app is not using Meteor 1.4
      image: 'abernix/meteord:base',
      // imagePort: 80, // (default: 80, some images EXPOSE different ports)
    },

    ssl: {
      // Enables let's encrypt (optional) 
      autogenerate: {
        email: 'jake@commongarden.org',
        domains: 'grow.commongarden.org' // comma seperated list of domains 
      }
    },

    // This is the maximum time in seconds it will wait
    // for your app to start
    // Add 30 seconds if the server has 512mb of ram
    // And 30 more if you have binary npm dependencies.
    deployCheckWaitTime: 60,

    // Show progress bar while uploading bundle to server
    // You might need to disable it on CI servers
    enableUploadProgressBar: false
  },

  mongo: {
    port: 27017,
    version: '3.4.1',
    servers: {
      one: {}
    }
  }
};

```

**Important:** you will also have to upload the `.pem` key you use to ssh to the EC2 instance.

Now you're ready to setup `mup`. Run:

```
mup setup
```

If you plan on using InfluxDB for event data be sure to edit `settings.json` as well:
```
{
  "INFLUX_URL": "URL_TO_INFLUXDB_INSTANCE"
}
```

If all has gone well, you should now be ready to deploy! Do so with:

```
mup deploy
```






