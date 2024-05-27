Presets are pre-configured setups created by the community. If you want a quick logging setup for your application, Logestic provides several presets to choose from. Currently, only 2 presets are installed by the author, but feel free to submit PRs to upload your preset to Logestic. Install a preset with this code:

```typescript
import { Elysia } from 'elysia';
import { Logestic } from 'logestic';

const app = new Elysia()
  .use(Logestic.preset('[preset-name]')) // or .preset('[preset-name]', options)
  // ...
  .listen(process.env.PORT, () => {
    console.log("Server started");
  });
```

The setup to add logging into your application is as simple as above. By default, these presets come with their colour scheme and configuration so you don't need to write any extra code. You may override their default options by passing in an [options object](https://github.com/cybercoder-naj/logestic/wiki/Logging-Configuration#Options) to the preset.

Here is a list of presets:

<details>
<summary>common</summary>
<pre>  .use(Logestic.preset('common'))</pre>
<img src="https://github.com/cybercoder-naj/logestic/blob/main/screenshots/common.png?raw=true" alt="Common Preset">
</details>

<details>
<summary>fancy</summary>
<pre>  .use(Logestic.preset('fancy'))</pre>
<img src="https://github.com/cybercoder-naj/logestic/blob/main/screenshots/fancy.png?raw=true" alt="Fancy Preset">
</details>

<details>
<summary>commontz</summary>
<blockquote>This preset is similar to <i>common</i> but the time logged is in the server's timezone.</blockquote>
<pre>  .use(Logestic.preset('commontz'))</pre>
<img src="https://github.com/cybercoder-naj/logestic/blob/main/screenshots/commontz.png?raw=true" alt="Fancy Preset">
</details>