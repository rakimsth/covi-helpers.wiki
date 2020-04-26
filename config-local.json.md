{
  "app": {
    "name": "{your-project-name}",
    "port": {your-own-port-number},
    "secret": "{your-own-secret}",
    "url": "{your-own-url}",
    "enableSocial": false
  },
  "cors": [],
  "db": {
    "url": "mongodb://localhost:27017/{db-name}"
  },
  "jwt": {
    "duration": {your-preferred-jwt-duration},
    "duration_long": {your-preferred-jwt-duration-long}
  },
  "services": {
    "nodemailer": {
      "service": "sparkpost",
      "auth": {
        "user": "",
        "pass": ""
      }
    },
    "facebook": {
      "key": "",
      "secret": "",
      "callback": "/auth/facebook/callback"
    },
    "google": {
      "key": "",
      "secret": "",
      "callback": "/auth/google/callback"
    }
  }
}
