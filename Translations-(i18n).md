## Introduction

When making requests to the API, the end-user can be led to encounter some text messages which can and should be translated to help him understand the response from the API.

## Behaviors

Despite the Association of Student being from France, all base strings from the project are written in English and French is moved as a secondary langage. You can found all base strings in the `src/i18n/en-US` directory, all adjacents directory are managed by our translating "service"

## Crowdin

> "Crowdin is a web-based platform that provides localization and translation management services for software and content developers. It allows organizations to collaborate with a crowd of translators and linguists to translate and adapt their products or content into multiple languages. Crowdin streamlines the localization process, making it more efficient and accessible for global audiences."  
>
> — <cite>ChatGPT 3.5</cite>

As Crowdin is [free to use for open-source projects](https://crowdin.com/page/open-source-project-setup-request), we created a special organisation to translate both the [Sith 4](https://github.com/ae-utbm/sith4) and the API: https://ae-utbm.crowdin.com, you can easily create an account for that organisation using either your Google account or GitHub profile.

Crowdin allows us to flowlessly manages translated files as they directly provide a [GitHub integration](https://ae-utbm.crowdin.com/u/projects/6/apps/system/github); Alas, this integration requires to use a GitHub account which led us to the creation of the [@ae-bot](https://github.com/ae-bot) bot account _(credentials are on the AE's bitwarden)_ and avoid having our personal account being used for the PRs; To edit the integration, you will need to log-in using the bot's crowdin account _(credentials are also on the bitwarden)_

> **Warning**
> To avoid all target langages to be pushed (e.g. [here](https://github.com/ae-utbm/api/pull/12)) at once when new source strings are added, [configure this page](https://ae-utbm.crowdin.com/u/projects/6/export) to skip untranslated strings & files

### Configure the GitHub Integration

Crowdin is configured with the `crowdin.yml` file present at the root of the project:

```yml
files:
  - source: /src/i18n/en-US/*.json
    translation: /src/i18n/%locale%/%original_file_name%
```

> **Note**  
> For easiness, a [personal user token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#personal-access-tokens-classic) has been used to setup the associated GitHub account to the integration, here [@ae-bot](https://github.com/ae-bot) _(the token can be found on the bitwarden)_

Everything else is managed trough the Crowdin interface [here](https://ae-utbm.crowdin.com/u/projects/6/apps/system/github) with the following settings:

#### 1. Repository

The repository should be set to this repository _(thanks captain obvious)_. But more importantly, the account used to set up the integration should have write access to it. In our case, [@ae-bot](https://github.com/ae-bot).

#### 2. Select branches for translation

<table>
  <thead>
    <th>Branch for Translation</th>
    <th>Service branch name</th>
  </thead>
  <tbody>
    <td><code>develop</code></td>
    <td><code>crowdin</code></td>
  </tbody>
</table>

This setting allows to select which branches should be translated (here only `develop`) and which branch should be used to push translations to (here `crowdin`).

#### 3. Sync options

- **Always import new translations from the repository**:  
  This set the integration to update Crowdin's translations files when repository is updated

- **Push sources**:  
  Allows users to edit source files from Crowdin (they will be pushed back to the watched branch with the PR)

- **Sync schedule**:  
  Set the frequency of the synchronization between Crowdin and the repository, currently set to 1 hour

- **Branch to sync automatically**:  
  `develop`

- **Default configuration file name**:  
  `crowdin.yml` (default value)

### Process

When new files or if current sources files are modified within the repository, Crowdin will automatically fetch those changes after some time _(see [this](#3-sync-options) to setup the frequency)_ and expose those new strings to be translated; 

Once some strings have been translated by Crowdin users, Crowdin will create a new PR authored by [@ae-bot](https://github.com/ae-bot) with `New Crowdin updates` as name, you can wait for new translations before merging the PR as newly translated strings will still be added to the PR.

## Within the API

Let's imagine we have the following translation file:

```jsonc
// src/i18n/en-US/example.json
{
  "foobaz": {
    "message": "{str} is awesome!"
  }
}
```

Then you can use `nestjs-i18n` to translate everything:

```ts
// src/app.controller.ts
import { Controller, Get } from '@nestjs/common';
import { I18n, I18nContext } from 'nestjs-i18n';

@Controller()
export class AppController {
  @Get()
  async getHello(@I18n() i18n: I18nContext) {
    return await i18n.t('test.HELLO');
  }
}
```

You can also do translation on your service as:

```ts
// src/app.service.ts
import { Injectable } from '@nestjs/common';
import { I18nContext, I18nService } from 'nestjs-i18n';


@Injectable()
export class AppService {
  constructor(private readonly i18n: I18nService) {}
  getHello(): string {
    return this.i18n.t('test.HELLO',{ lang: I18nContext.current().lang });
  }
}
```

> **Important**
> The filename should always be added when referencing a string, e.g. `example.foobaz.message` is valid while `foobaz.message` is not.
> You can use the type definition to ensure that the keys you're using are defined:
> ```ts
> import type { I18nTranslations } from '#types/api';
> import { Path } from 'nestjs-i18n';
> 
> type keys = Path<I18nTranslations>; // -> 'example.foobaz.message' | 'example.foobaz' | 'example'
> ```

> **Note**
> For more information, you can consult the [nestjs-i18n](https://nestjs-i18n.com/quick-start) website