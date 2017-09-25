# MMM-Assistant
Voice commander and Google-Assistant integrated for MagicMirror

## Installation & Dependencies
1. You SHOULD have a mic and speaker which can be used for recording and playing.
2. You SHOULD be able to execute below commands on terminal.
```sh
arecord -d 10 test.wav && aplay test.wav
```
If fails, You should find the way to use mic and speaker on your MagicMirror. But I cannot give you a help about that kind of problem.

3. This module MIGHT NOT be executed on RPI Zero or RPI 1. Because scripts are written in ES6 styles and there are some dependencies of advanced node and Electron. I didn't test this on RPI Zero or 1. 

### Step 1. pre-reqs
all required node modules are described in `package.json` but you might need some pre-reqs.
```sh
sudo apt-get update 
sudo apt-get upgrade 
sudo apt-get install libmagic-dev libatlas-base-dev libasound2-dev sox libsox-fmt-all libttspico-utils
```
I think, for RPI and ATB, this is enough. But for other platform or in some cases, you may need additional reqs.
In that case, See below links;
- https://github.com/TooTallNate/node-speaker
- https://github.com/endoplasmic/node-record-lpcm16
- https://www.npmjs.com/package/node-aplay
- https://github.com/Kitt-AI/snowboy

### Step 2. Install module
```sh
cd <Your MagicMirror Direcotry>/modules
git clone https://github.com/eouia/MMM-Assistant
cd MMM-Assistant
npm install
```

### Step 3. Requirements.
#### 3-1) Auth for Google Assistant & Cloud Speech
You need to get a JSON file for OAuth2 permissions. 
https://developers.google.com/assistant/sdk/develop/grpc/config-dev-project-and-account
Create a project for MagicMirror. Enable `Google Assistant API` and `Google Cloud Speech API`.

After download JSON file, rename it `secret.json` and put that file into `MMM-Assistant` directory.
Then execute this on your MagicMirror terminal.(not via SSH)
```sh
cd <Your MagicMirror Direcotry>/modules/MMM-Assistant
node google-auth.js
```
It will try to open the browser for getting some credential keystring. copy and paste it where the `google-auth.js` prompts.
After that, you can test Google-Assistant on terminal.

Now, you can find `token.js` under `resources` directory. Keep it safely.

**Important** Step 3-1) SHOULD be done before **Step 4.**

#### 3-2) `.pmdl` for snowboy hotword detection.
This module needs 2 hotword models at least, one for activating Google-Assistant mode and the other for activating voice-commander mode. 
By default, `smart_mirror.umdl` and `snowboy.umdl` universal models(`.umdl`)are provided. You can add or change them with your personal models(`.pmdl`)
Go to https://snowboy.kitt.ai/ and get `.pmdl` for your voice.

### Step 4. Post Installation
```sh
cd <Your MagicMirror Direcotry>/modules/MMM-Assistant
npm install --save-dev electron-rebuild && ./node_modules/.bin/electron-rebuild --pre-gyp-fix
```
It takes somewhat long time.

## Configuration

### Simple version
```javascript
{
  module: 'MMM-Assistant',
  position: 'bottom_left',
  config: {
    stt: {
      auth: [
        {
          projectId:'<your projectId>', //REQUIRED
          keyFilename: '<your project key file location>' //REQUIRED
        },
      ]
    }
  }
},
```

### Full version & default values
```javascript
{
  module: 'MMM-Assistant',
  position: 'bottom_left',
  config: {
    assistant: {
      auth: {
        keyFilePath: "secret.json", //When you want to change the location of this file, set this.
        savedTokensPath: "resources/tokens.js" //When you want to change the location of this file, set this.
      },
      audio: {
        encodingIn: "LINEAR16", //Ignore this. I think you don't need to change this.
        sampleRateOut: 16000 //Ignore this. I think you don't need to change this.
      }
    },
    snowboy: {
      models: [
        {
          file: "resources/smart_mirror.umdl",
          sensitivity: 0.5,
          hotwords : "MIRROR" //One of models should be "MIRROR"
        },
        {
          file: "resources/snowboy.umdl",
          sensitivity: 0.5,
          hotwords : "ASSISTANT" //One of models should be "ASSISTANT"
        }
      ]
    },
    record: {
      threshold: 0, //Ignore this. I think you don't need to change this.
      verbose:false, //true for checking recording status.
      recordProgram: 'arecord', //You can use 'rec', 'sox'. But I recommend use 'arecord'.
      silence: 2.0 //Ignore this. I think you don't need to change this.
    },
    stt: {
      auth: [{
        projectId: '<your google Project ID>', //ProjectId from Google Console
        keyFilename: '<your google Project Key File>'
      }], //You can use multi accounts for saving money.
      request: {
        encoding: 'LINEAR16', //Ignore this. I think you don't need to change this.
        sampleRateHertz: 16000, //Ignore this. I think you don't need to change this.
        languageCode: 'en-US' //See https://cloud.google.com/speech/docs/languages
      },
    },
    speak: {
      useAlert: true, //If you want to show the text of speech, set this true. But It could be ignored by command of modules directly.
      language: 'en-US', //If you want to set the default language of speech of command result, set this.
    },
    alias: [
      {
        "help :command" : ["teach me :command", "what is :command"]
      }
    ] // You can use aliases for difficult pronunciation or easy using.
  }
},

```
> available languageCodes for STT : See https://cloud.google.com/speech/docs/languages


> available languages for speak :  
    `en-US`   English, 
    `en-GB`   Great Britain, 
    `de-DE`   German, 
    `es-ES`   Spanish, 
    `fr-FR`   French, 
    `it-IT`   Italian
> Other language supports are not yet. (I cannot find any easy way for implements. I hope someone to help me.)  