The Slack addon is completely decoupled from the core library.


Create interface

```javascript
const Slack = require('deployrjs/addons/slack')('YOUR_SLACK_HOOK_URL');
```

You can set the channel and username as well
```javascript
const Slack = require('deployrjs/addons/slack')('YOUR_SLACK_HOOK_URL', {
    username: 'Beta deployment',
    channel: '#project',
});
```

Use the interface

```javascript
deployment.listen((action, pull) => {
    Slack.post('Starting deployment...');

    pull().then(() => exec('npm run build')).then(() => {
        Slack.post('Deployed! :D')
    })
});
```