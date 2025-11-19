## A description of our project’s logging strategy:

For this assignment, our group replaced ```console.log``` statements with our new loggers log statements in our backend. Each backend controller function and configurations uses these logs using the four granularities: debug, info, warn, error, each more than 5 times. The logger is used when catching errors, displaying warnings, as well as providing info and various logs for debugging.

## A description of the logging framework:

We used the logging framework [Winston](https://github.com/winstonjs/winston)

Winston was designed as a simple and universal logging library with support for many transporters (places to store our logs). First, create the logger with its corresponding level, format, and transports as I did. Additionally I used an additional package winston-cloudwatch in order to connect the logs to AWS CloudWatch.

```js
AWS.config.update({
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  region: process.env.AWS_REGION,
});

const cwLogs = new AWS.CloudWatchLogs();

// makes sure only in production will it not show debug logs otherwise will show
const level = process.env.NODE_ENV === "production" ? "info" : "debug";

const myFormat = printf(({ level, message, timestamp }) => {
  return `${timestamp} [${level}]: ${message}`;
});

const logger = winston.createLogger({
  level,
  format: combine(winston.format.colorize(), timestamp(), myFormat),
  transports: [new winston.transports.Console()],
});

// cw for my account
const cw = new WinstonCloudwatch({
  logGroupName: "Course-Chat",
  logStreamName: `Course-Chat-Winston-Logging`,
  awsOptions: cwLogs,
  awsRegion: process.env.AWS_REGION,
  jsonMessage: false,
  uploadRate: 2000,
});

logger.add(cw);

```
## A description of the logging console:

The logging console we used was Winston's built-in `Console` transport. Each of our logs were marked with a timestamp as well as colorized.

```js
  format: combine(winston.format.colorize(), timestamp(), myFormat),
  transports: [new winston.transports.Console()],
```

## Permalink to recent run: [Link](https://github.com/CSCI-40500-Fall-2025/Course-Chat/actions/runs/19448553514/job/55648409567)

Most logs show up only as you use the controllers, but these default config logs were still shown during the test.

***


### [Link to 'debug' log](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/b3837a11c4dbaecc31ab142d137bedf69ff1c68a/backend/config/db.js#L10)

### [Link to 'error' log](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/b3837a11c4dbaecc31ab142d137bedf69ff1c68a/backend/config/db.js#L12)

### [Link to 'warn' log](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/b3837a11c4dbaecc31ab142d137bedf69ff1c68a/backend/controllers/announcementController.js#L19)

### [Link to 'info' log](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/b3837a11c4dbaecc31ab142d137bedf69ff1c68a/backend/controllers/announcementController.js#L39)

---
### Logging console URL will be provided in Brightspace submission (AWS Cloudwatch).

Image Example (Logs as I used the app):
---
<img src="https://res.cloudinary.com/dmicnvn4v/image/upload/v1763488087/Screenshot_2025-11-18_at_12.48.04_PM_uh40pl.png" alt="CW Image" width="800"/>

