[Welcome to the peaks.js wiki!](https://github.com/aibolem/peaks.js/wiki/Home/)

https://aibolem.github.io/peaks.js/demo/index2.html

<img width="398" height="438" alt="image" src="https://github.com/user-attachments/assets/8783c4f4-aa7d-4001-8ac3-605280a7fa23" />

https://aibolem.github.io/peaks.js/demo/index.html

<img width="391" height="335" alt="image" src="https://github.com/user-attachments/assets/42668526-ff0b-4166-b83c-e483a3b273ef" />


in index 1 probably error inside:

```
for (var i = 0; i < segments.length; i++) {

   var segment = segments[i];
    
   var row = '<tr>' +
   '<td>' + segment.id + '</td>' +
   '<td><input data-action="update-segment-label" type="text" value="' + segment.labelText + '" data-id="' + segment.id + '"/></td>' +
   '<td><input data-action="update-segment-start-time" type="number" value="' + segment.startTime + '" data-id="' + segment.id + '"/></td>' +
   '<td><input data-action="update-segment-end-time" type="number" value="' + segment.endTime + '" data-id="' + segment.id + '"/></td>' +
   '<td>' + '<a href="#' + segment.id + '" data-action="play-segment" data-id="' + segment.id + '">Play</a>' + '</td>' +
   '<td>' + '<a href="#' + segment.id + '" data-action="loop-segment" data-id="' + segment.id + '">Loop</a>' + '</td>' +
   '<td>' + '<a href="#' + segment.id + '" data-action="remove-segment" data-id="' + segment.id + '">Remove</a>' + '</td>' +
   '</tr>';
    
   html += row;
   }

```

# d3e not loading 

https://aibolem.github.io/waveform-data.js/demo/d3.html

<img width="606" height="218" alt="image" src="https://github.com/user-attachments/assets/9c10f555-4b26-4f45-b677-c848696bf457" />


https://aibolem.github.io/peaks.js/demo/webaudio.html

<img width="391" height="300" alt="image" src="https://github.com/user-attachments/assets/b34c494e-86c9-411c-9a40-06407ea5a520" />

https://aibolem.github.io/peaks.js/demo/zoomable-waveform.html

<img width="387" height="270" alt="image" src="https://github.com/user-attachments/assets/6bad1760-dc04-4d5c-806e-9dbaf10a43a5" />

https://aibolem.github.io/peaks.js/demo/overview-waveform.html

<img width="390" height="256" alt="image" src="https://github.com/user-attachments/assets/566de9b6-314c-4a88-9fe1-c47a0f3bbecb" />

https://aibolem.github.io/peaks.js/demo/cue-events.html

<img width="388" height="281" alt="image" src="https://github.com/user-attachments/assets/1b05b6f0-9daa-4f34-8155-01baadafb452" />

https://aibolem.github.io/peaks.js/demo/set-source.html

https://aibolem.github.io/peaks.js/demo/multi-channel.html

https://aibolem.github.io/peaks.js/demo/custom-markers/

https://aibolem.github.io/peaks.js/demo/overlay-segments.html

https://aibolem.github.io/peaks.js/demo/external-player.html

<img width="392" height="277" alt="image" src="https://github.com/user-attachments/assets/427b7415-0fa4-4166-9062-d67cb30b17a2" />

https://aibolem.github.io/peaks.js/demo/scrollbar.html


# Ny package.json (Раскаже период Язон) schtimt! ... ბბაბოციაა ...

https://aibolem.github.io/peaks.js/demo/index.html



https://codepen.io/barionleg/pen/XJpwGMN
https://codepen.io/barionleg/full/XJpwGMN

<img width="495" height="244" alt="image" src="https://github.com/user-attachments/assets/98a2cc7c-2a10-4d59-a0fb-66ce95eaa94f" />

```

	      RGB_PAREN = 'rgb(',
	      COLORS = {
	        aliceblue: [240, 248, 255],
	        antiquewhite: [250, 235, 215],
	        aqua: [0, 255, 255],
	        aquamarine: [127, 255, 212],
	        azure: [240, 255, 255],
	        beige: [245, 245, 220],
	        bisque: [255, 228, 196],
	        black: [0, 0, 0],
	        blanchedalmond: [255, 235, 205],
	        blue: [0, 0, 255],
	        blueviolet: [138, 43, 226],
	        brown: [165, 42, 42],
	        burlywood: [222, 184, 135],
	        cadetblue: [95, 158, 160],
	        chartreuse: [127, 255, 0],
	        chocolate: [210, 105, 30],
	        coral: [255, 127, 80],
	        cornflowerblue: [100, 149, 237],
	        cornsilk: [255, 248, 220],
	        crimson: [220, 20, 60],
	        cyan: [0, 255, 255],
	        darkblue: [0, 0, 139],
	        darkcyan: [0, 139, 139],
	        darkgoldenrod: [184, 132, 11],
	        darkgray: [169, 169, 169],
	        darkgreen: [0, 100, 0],
	        darkgrey: [169, 169, 169],
	        darkkhaki: [189, 183, 107],
	        darkmagenta: [139, 0, 139],
	        darkolivegreen: [85, 107, 47],
	        darkorange: [255, 140, 0],
	        darkorchid: [153, 50, 204],
	        darkred: [139, 0, 0],
	        darksalmon: [233, 150, 122],
	        darkseagreen: [143, 188, 143],
	        darkslateblue: [72, 61, 139],
	        darkslategray: [47, 79, 79],
	        darkslategrey: [47, 79, 79],
	        darkturquoise: [0, 206, 209],
	        darkviolet: [148, 0, 211],
	        deeppink: [255, 20, 147],
	        deepskyblue: [0, 191, 255],
	        dimgray: [105, 105, 105],
	        dimgrey: [105, 105, 105],
	        dodgerblue: [30, 144, 255],
	        firebrick: [178, 34, 34],
	        floralwhite: [255, 255, 240],
	        forestgreen: [34, 139, 34],
	        fuchsia: [255, 0, 255],
	        gainsboro: [220, 220, 220],
	        ghostwhite: [248, 248, 255],
	        gold: [255, 215, 0],
	        goldenrod: [218, 165, 32],
	        gray: [128, 128, 128],
	        green: [0, 128, 0],
	        greenyellow: [173, 255, 47],
	        grey: [128, 128, 128],
	        honeydew: [240, 255, 240],
	        hotpink: [255, 105, 180],
	        indianred: [205, 92, 92],
	        indigo: [75, 0, 130],
	        ivory: [255, 255, 240],
	        khaki: [240, 230, 140],
	        lavender: [230, 230, 250],
	        lavenderblush: [255, 240, 245],
	        lawngreen: [124, 252, 0],
	        lemonchiffon: [255, 250, 205],
	        lightblue: [173, 216, 230],
	        lightcoral: [240, 128, 128],
	        lightcyan: [224, 255, 255],
	        lightgoldenrodyellow: [250, 250, 210],
	        lightgray: [211, 211, 211],
	        lightgreen: [144, 238, 144],
	        lightgrey: [211, 211, 211],
	        lightpink: [255, 182, 193],
	        lightsalmon: [255, 160, 122],
	        lightseagreen: [32, 178, 170],
	        lightskyblue: [135, 206, 250],
	        lightslategray: [119, 136, 153],
	        lightslategrey: [119, 136, 153],
	        lightsteelblue: [176, 196, 222],
	        lightyellow: [255, 255, 224],
	        lime: [0, 255, 0],
	        limegreen: [50, 205, 50],
	        linen: [250, 240, 230],
	        magenta: [255, 0, 255],
	        maroon: [128, 0, 0],
	        mediumaquamarine: [102, 205, 170],
	        mediumblue: [0, 0, 205],
	        mediumorchid: [186, 85, 211],
	        mediumpurple: [147, 112, 219],
	        mediumseagreen: [60, 179, 113],
	        mediumslateblue: [123, 104, 238],
	        mediumspringgreen: [0, 250, 154],
	        mediumturquoise: [72, 209, 204],
	        mediumvioletred: [199, 21, 133],
	        midnightblue: [25, 25, 112],
	        mintcream: [245, 255, 250],
	        mistyrose: [255, 228, 225],
	        moccasin: [255, 228, 181],
	        navajowhite: [255, 222, 173],
	        navy: [0, 0, 128],
	        oldlace: [253, 245, 230],
	        olive: [128, 128, 0],
	        olivedrab: [107, 142, 35],
	        orange: [255, 165, 0],
	        orangered: [255, 69, 0],
	        orchid: [218, 112, 214],
	        palegoldenrod: [238, 232, 170],
	        palegreen: [152, 251, 152],
	        paleturquoise: [175, 238, 238],
	        palevioletred: [219, 112, 147],
	        papayawhip: [255, 239, 213],
	        peachpuff: [255, 218, 185],
	        peru: [205, 133, 63],
	        pink: [255, 192, 203],
	        plum: [221, 160, 203],
	        powderblue: [176, 224, 230],
	        purple: [128, 0, 128],
	        rebeccapurple: [102, 51, 153],
	        red: [255, 0, 0],
	        rosybrown: [188, 143, 143],
	        royalblue: [65, 105, 225],
	        saddlebrown: [139, 69, 19],
	        salmon: [250, 128, 114],
	        sandybrown: [244, 164, 96],
	        seagreen: [46, 139, 87],
	        seashell: [255, 245, 238],
	        sienna: [160, 82, 45],
	        silver: [192, 192, 192],
	        skyblue: [135, 206, 235],
	        slateblue: [106, 90, 205],
	        slategray: [119, 128, 144],
	        slategrey: [119, 128, 144],
	        snow: [255, 255, 250],
	        springgreen: [0, 255, 127],
	        steelblue: [70, 130, 180],
	        tan: [210, 180, 140],
	        teal: [0, 128, 128],
	        thistle: [216, 191, 216],
	        transparent: [255, 255, 255, 0],
	        tomato: [255, 99, 71],
	        turquoise: [64, 224, 208],
	        violet: [238, 130, 238],
	        wheat: [245, 222, 179],
	        white: [255, 255, 255],
	        whitesmoke: [245, 245, 245],
	        yellow: [255, 255, 0],
	        yellowgreen: [154, 205, 5]
	      },
	      RGB_REGEX = /rgb\((\d{1,3}),(\d{1,3}),(\d{1,3})\)/;

```

thanks 2:  https://github.com/cdnjs/cdnjs/pull/11138


**Note:** Ongoing development of this project has moved to https://codeberg.org/chrisn/peaks.js.

[![Build Status](https://github.com/bbc/peaks.js/actions/workflows/node.js.yml/badge.svg?branch=master)](https://github.com/bbc/peaks.js/actions) [![npm](https://img.shields.io/npm/v/peaks.js.svg)](https://www.npmjs.com/package/peaks.js)

<p align="center">
  <a href="https://github.com/bbc/peaks.js"><img src="peaks-logo.svg" alt="Peaks.js" height="120" /></a>
</p>

#

<p align="center">
  <strong>A client-side JavaScript component to display and interact with audio waveforms in the browser</strong>
</p>

![](https://github.com/bbc/peaks.js/blob/master/peaks.png?raw=1)

Peaks.js uses the HTML canvas element to display the waveform at different zoom levels, and has configuration options to allow you to customize the waveform views. Peaks.js allows users to interact with the waveform views, including zooming and scrolling, and creating point or segment markers that denote content to be clipped or for reference, e.g., distinguishing music from speech or identifying different music tracks.

### Features

* Zoomable and scrollable waveform view
* Fixed width waveform view
* Mouse, touch, scroll wheel, and keyboard interaction
* Client-side waveform computation, using the Web Audio API, for convenience
* Server-side waveform computation, for efficiency
* Mono, stereo, or multi-channel waveform views
* Create point or segment marker annotations
* Customizable waveform views

You can read more about the project and see a demo [here](https://waveform.prototyping.bbc.co.uk/).

# Contents

- [Installing Peaks.js](#installing-peaksjs)
  - [Add a script tag](#add-a-script-tag)
  - [Install with npm](#install-with-npm)
- [Add Peaks.js to your web page](#add-peaksjs-to-your-web-page)
- [Initialize Peaks.js](#initialize-peaksjs)
  - [Using a script tag](#using-a-script-tag)
  - [Using an ES2015 module import](#using-an-es2015-module-import)
- [Generating waveform data](#generating-waveform-data)
  - [Pre-computed waveform data](#pre-computed-waveform-data)
  - [Web Audio based waveform data](#web-audio-based-waveform-data)
- [Next steps](#next-steps)
- [Demos](#demos)
- [API](#api)
- [Building Peaks.js](#building-peaksjs)
  - [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Credits](#credits)

# Installing Peaks.js

You can start using Peaks.js by either including the UMD bundle in a `<script>` tag in your web page, or by installing it using `npm` or `yarn` and including it in your module bundle with [Webpack](https://webpack.js.org/), [Rollup](https://rollupjs.org/), [Parcel](https://parceljs.org/), etc.

## Add a script tag

To add the Peaks.js UMD bundle to your web page, add a `<script>` tag:

```html
<script src="https://unpkg.com/peaks.js/dist/peaks.js"></script>
```

The UMD bundle is available at [unpkg](https://unpkg.com/peaks.js) and [cdnjs](https://cdnjs.com/libraries/peaks.js).

## Install with npm

We recommend that you use an ES module bundler.

Run the following commands to include Peaks.js in your module bundle:

```bash
npm install --save peaks.js
npm install --save konva
npm install --save waveform-data
```

Note that Peaks.js uses [Konva](https://konvajs.org/) and [waveform-data](https://github.com/bbc/waveform-data.js) as peer dependencies, so you must also install those modules.

# Add Peaks.js to your web page

To include Peaks.js in your web page, you need to add container `<div>` elements that Peaks.js will use to render the waveform views, and a [media element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) for your audio or video content. Here is an example HTML fragment:

```html
<div id="zoomview-container"></div>
<div id="overview-container"></div>
<audio id="audio">
  <source src="sample.mp3" type="audio/mpeg">
  <source src="sample.ogg" type='audio/ogg codecs="vorbis"'>
</audio>
```

The container `div`s should be left empty, as shown above, as their content will be replaced by the waveform view `canvas` elements. They should also be styled to have the desired width and height:

```css
#zoomview-container, #overview-container {
  width: 1000px;
  height: 100px;
}
```

# Initialize Peaks.js

The next step is to initialize a `Peaks` instance with [`Peaks.init()`](doc/API.md#initialization) and your configuration options.

The following examples show how to initialize Peaks.js with a minimal configuration. Refer to the [Configuration](doc/API.md#configuration) section in the API documentation for details of all the available options.

## Using a script tag

```html
<script src="https://unpkg.com/peaks.js/dist/peaks.js"></script>
<script>
(function(Peaks) {
  const options = {
    zoomview: {
      container: document.getElementById('zoomview-container')
    },
    overview: {
      container: document.getElementById('overview-container')
    },
    mediaElement: document.getElementById('audio'),
    webAudio: {
      audioContext: new AudioContext()
    }
  };

  Peaks.init(options, function(err, peaks) {
    if (err) {
      console.error(`Failed to initialize Peaks instance: ${err.message}`);
      return;
    }

    // Do something when the waveform is displayed and ready
  });
})(peaks);
</script>
```

## Using an ES2015 module import

```javascript
import Peaks from 'peaks.js';

const options = {
  zoomview: {
    container: document.getElementById('zoomview-container')
  },
  overview: {
    container: document.getElementById('overview-container')
  },
  mediaElement: document.getElementById('audio'),
  webAudio: {
    audioContext: new AudioContext()
  }
};

Peaks.init(options, function(err, peaks) {
  if (err) {
    console.error('Failed to initialize Peaks instance: ' + err.message);
    return;
  }

  // Do something when the waveform is displayed and ready
});
```

# Generating waveform data

Peaks.js creates its audio waveform visualization by processing the audio to produce waveform data. There are two ways that you can do this:

* Pre-compute the waveform data from the audio, using [audiowaveform](https://github.com/bbc/audiowaveform), and provide the data to Peaks.js from your web server
* Compute the waveform data in the browser using the Web Audio API

Using the Web Audio API can work well for short audio files, but involves downloading the entire audio file to the browser and is CPU intensive. Pre-computing the waveform data is preferable for longer audio files, because it saves your users' bandwidth and allows the waveform to be rendered faster.

## Pre-computed waveform data

Peaks.js uses waveform data files produced by [audiowaveform](https://github.com/bbc/audiowaveform). These can be generated in either binary (.dat) or JSON format. Binary format is preferred because of the smaller file size (including after gzip or Brotli compression).

You should also use the `-b 8` option when generating waveform data files, as Peaks.js does not currently support 16-bit waveform data files, and also to minimise file size.

To generate a binary waveform data file:

```
audiowaveform -i sample.mp3 -o sample.dat -b 8
```

To generate a JSON format waveform data file:

```
audiowaveform -i sample.mp3 -o sample.json -b 8
```

Refer to the audiowaveform [documentation](https://github.com/bbc/audiowaveform) for full details of the available command line options, or use the manual page:

```bash
man audiowaveform
```

Once you have created a waveform data file, you can use this from Peaks.js by passing a `dataUri` option to `Peaks.init()`:

```javascript
import Peaks from 'peaks.js';

const options = {
  zoomview: {
    container: document.getElementById('zoomview-container')
  },
  overview: {
    container: document.getElementById('overview-container')
  },
  mediaElement: document.getElementById('audio'),
  dataUri: {
    arraybuffer: 'sample.dat' // or json: 'sample.json'
  }
};

Peaks.init(options, function(err, peaks) {
  // Do something when the waveform is displayed and ready, or handle errors
});
```

## Web Audio based waveform data

Peaks.js can use the [Web Audio API](https://www.w3.org/TR/webaudio/) to generate waveforms, which means you do not have to pre-compute a waveform data file beforehand.

To use Web Audio, omit the `dataUri` option and instead pass a `webAudio` object that contains an `AudioContext` instance. Your browser must [support](https://caniuse.com/#feat=audio-api) the Web Audio API.

```js
import Peaks from 'peaks.js';

const audioContext = new AudioContext();

const options = {
  zoomview: {
    container: document.getElementById('zoomview-container')
  },
  overview: {
    container: document.getElementById('overview-container')
  },
  mediaElement: document.getElementById('audio'),
  webAudio: {
    audioContext: audioContext,
    scale: 128,
    multiChannel: false
  }
};

Peaks.init(options, function(err, peaks) {
  // Do something when the waveform is displayed and ready, or handle errors
});
```

Alternatively, if you have an `AudioBuffer` containing decoded audio samples, e.g., from
[AudioContext.decodeAudioData](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/decodeAudioData)
then an `AudioContext` is not needed:

```js
import Peaks from 'peaks.js';

const audioContext = new AudioContext();

// arrayBuffer contains the encoded audio (e.g., MP3 format)
audioContext.decodeAudioData(arrayBuffer)
  .then(function(audioBuffer) {
    const options = {
      zoomview: {
        container: document.getElementById('zoomview-container')
      },
      overview: {
        container: document.getElementById('overview-container')
      },
      mediaElement: document.getElementById('audio'),
      webAudio: {
        audioBuffer: audioBuffer
      }
    };

    Peaks.init(options, function(err, peaks) {
      // Do something when the waveform is displayed and ready, or handle errors
    });
  });
```

# Next steps

We recommend that you take a look at the [demos](#demos), which show how to use the various options and APIs that Peaks.js provides.

Refer to the [API documentation](doc/API.md) for details of all the available configuration options and the API methods and events, and to [Customizing Peaks.js](doc/customizing.md) for more information on advanced customization options.

If you're having difficulty, please refer to the [Frequently Asked Questions](doc/faq.md) page or raise an [issue](https://github.com/bbc/peaks.js/issues).

# Demos

The [demo](demo) folder contains some working examples of Peaks.js in use. To view these, enter the following commands:

```bash
git clone git@github.com:bbc/peaks.js.git
cd peaks.js
npm install
npm start
```

and then open your browser at http://localhost:8080.

There are also some example projects that show how to use Peaks.js with popular JavaScript frameworks:

* [React](https://github.com/chrisn/peaksjs-react-example)
* [Angular](https://github.com/chrisn/peaksjs-angular-example)

# API

Refer to the [API documentation](doc/API.md) for details of all the available configuration options and the API methods and events, and to [Customizing Peaks.js](doc/customizing.md) for more information on advanced customization options.

If you're updating your code to use a new release of Peaks.js, please refer to the [Version Migration Guide](doc/migration-guide.md) for details of any breaking API changes.

# Building Peaks.js

This section describes how to build Peaks.js locally, if you want to modify the code or contribute changes.

The first step is to clone the git repository and install the dependencies:

```bash
git clone git@github.com:bbc/peaks.js.git
cd peaks.js
npm install
```

Next, use the following command to build the library:

```bash
npm run build
```

This will produce various builds of Peaks.js:

* `dist/peaks.js` and `dist/peaks.min.js` are stand-alone UMD modules that contain all dependencies. Note that [custom markers](doc/customizing.md#point-and-segment-markers) do not work with these builds. See the [FAQ](doc/faq.md) for more details

* `dist/peaks.esm.js` is an ES module bundle that does not include the Konva.js and waveform-data.js dependencies

* `dist/peaks.ext.js` and `dist/peaks.ext.min.js` are UMD builds that do not include the Konva.js and waveform-data.js dependencies

The build also creates an associated [source map](https://web.dev/source-maps/) for each JavaScript file.

## Testing

Tests run in Karma using Mocha, Chai, and Sinon.

 - `npm test` should work for simple one time testing.
 - `npm test -- --glob %pattern%` to run selected tests only
 - `npm run test-watch` if you are developing and want to repeatedly run tests in a browser on your machine.
 - `npm run test-watch -- --glob %pattern%` is also available

# Contributing

If you'd like to contribute to Peaks.js, please take a look at our [contributor guidelines](CONTRIBUTING.md).

# License

See [COPYING](COPYING).

This project includes sample audio from the BBC radio programme [Desert Island Discs](https://en.wikipedia.org/wiki/File:Alice_walker_bbc_radio4_desert_island_discs_19_05_2013.flac), used under the terms of the [Creative Commons 3.0 Unported License](http://creativecommons.org/licenses/by/3.0/).

# Credits

This software was written by:

- [Chris Finch](https://github.com/chrisfinch)
- [Thomas Parisot](https://github.com/oncletom)
- [Chris Needham](https://github.com/chrisn)

Thank you to all our [contributors](https://github.com/bbc/peaks.js/graphs/contributors).

# Copyright

Copyright 2025 British Broadcasting Corporation
