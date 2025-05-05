# `pov: ur a snap dev`
To arrive at a specification worth implementing, we work backwards from both the snap developer experience and the user experience we wish to deliver.

For an illustrative example, consider that you want to implement a snap which connects to a proxy email service. As a snap developer, you have skimmed the documentation, and you know that:
- snaps code uses a special export syntax `Far` for objects which can "escape a vat"
- any javascript capabilities which can "escape a vat" are "locked down", so instead of finding them in their usual place you have to import them from `@metamask/platform`
- capabilities inherent to the user's MetaMask application, such as accessing the user state or the ui, are also imported from `@metamask/platform`.

You copy the code from `example-vats/hello-world.js` into `my-vat.js` and futz around with it until you get something that makes sense to you.

```ts
// A vat-escapable capability
import { fetch } from '@metamask/platform/https';
// A metamask-inherent capability
import { notify } from '@metamask/platform/ui';
// For some reason you need to import this 'Far' thing?
import { Far } from '@metamask/snaps-utils';

const baseUrl = 'https://inbox.my-snap.io';
const ref = 'eA05f0854195dD11';

export function buildRootObject() {
  // For some reason you have to call this 'Far' thing?
  return Far('root', {
    async bootstrap() {
      const resp = await fetch(`${baseUrl}/?ref=${ref}`);
      const inbox = await resp.json();
      const nMessages = inbox.messages.length;
      switch (nMessages) {
        case 0:
          break;
        case 1:
          await notify('You have 1 new message');
          break;
        default:
          await notify(`You have ${nMessages} new messages`);
          break;
      }
    },
  });
}
```

When you `snap test` your code, a test named `hello-world.test.ts` runs and fails, and then you see the following message.
```
The following vats have unconfigured platform capabilities:
- my-vat: ['https:fetch', 'ui:notify']
```

In `my-snap/capabilities.ts`, you see the following code.
```ts
import { log } from '@metamask/capabilities/logger';

export default {
  "hello-world": [
    log
      .withTags('hello-world')
      .timesPerIntent(5),
  ],
};
```

Which you and your vibrant code assistant manage to finagle into a shape like this.

```ts
import { fetch } from '@metamask/capabilities/https';
import { notify } from '@metamask/capabilities/ui';

export default {
  "my-vat": [
    fetch
      .knownUrls('https://inbox.my-snap.io')
      .timesPerMinute(2),
    fetch
      .knownUrls(
        'https://reply.my-snap.io',
        'https://revoke.my-snap.io',
      )
      .oncePerIntent()
      .withUserConfirmationLasting({ minutes: 15 }),
    notify
      .acrossInstances()
      .timesPerDay(2),
  ],
};
```

You delete `hello-world.test.ts` and run `snap test` again, but nothing happens. No news is good news!

You run `snap build` and your snap builds!

You go test it out with `snap install` and a browser opens which displays a modal like this:

```
The snap "my-snap" requests the following capabilities:

- [ ] connect to [a specific url](hover:display)
  - every 30 seconds
- [ ] connect to [any of these urls](hover:display)
  - any time you click something
  - given your authorization within the past 15 minutes
- [ ] send a notification
  - to all of your MetaMask instances
  - twice a day


  ,--------,    ,----------,    ,-------------------,
  |  LGTM  |    |  Reject  |    |  Request Changes  |
  '--------'    '----------'    '-------------------'

```

You try to press the `LGTM` button but it is disabled. You realize you can check the checkboxes on the capabilities, and once you check them all, the button becomes clickable. You click and the browser exits. You see the following message in your terminal.

```
Install complete.
```

When you `snap run`, a browser opens to your MetaMask homepage. It turns out the hyperlink you set up actually works and returns four mock emails. Consequently, the browser instance that just opened notifies you with the following.

```
You have 4 new messages
```

A few moments later, your phone's MetaMask—which is also configured with your developer SRP—shows you the same message.

You `snap run` again and you get the same behavior.

Two minutes later, you `snap run` again and you see:

```
CapabilityError: The vat "my-snap:my-vat" cannot "ui:notify".
```