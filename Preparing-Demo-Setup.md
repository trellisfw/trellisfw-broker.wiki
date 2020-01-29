# Demo Setup for Trellis++

Use the Broker and Regulator in the mobile layout.

```
 ~/repos/trellisfw/demo 
   git clone https://github.com/trellisfw/trellisfw-broker.git
Cloning into 'trellisfw-broker'...
remote: Enumerating objects: 316, done.
remote: Counting objects: 100% (316/316), done.
remote: Compressing objects: 100% (135/135), done.
remote: Total 881 (delta 194), reused 283 (delta 176), pack-reused 565
Receiving objects: 100% (881/881), 513.23 KiB | 4.07 MiB/s, done.
Resolving deltas: 100% (555/555), done.
```

```
  ~/repos/trellisfw/demo 
   cd trellisfw-broker                         29.01.20    13:45:38 

  ~/repos/trellisfw/demo/trellisfw-broker     master 
   npm install                                 29.01.20    13:45:42 
npm WARN deprecated popper.js@1.16.1: You can find the new Popper v2 at @popperjs/core, this package is dedicated to the legacy v1
npm WARN deprecated babel-preset-latest@6.24.1: We're super 😸  excited that you're trying to use ES2017+ syntax, but instead of making more yearly presets 😭 , Babel now has a better preset that we recommend you use instead: npm install babel-preset-env --save-dev. preset-env without options will compile ES2015+ down to ES5 just like using all the presets together and thus is more future proof. It also allows you to target specific browsers so that Babel can do less work and you can ship native ES2015+ to user 😎 ! We are also in the process of releasing v7, so please give http://babeljs.io/blog/2017/09/12/planning-for-7.0 a read and help test it out in beta! Thanks so much for using Babel 🙏, please give us a follow on Twitter @babeljs for news on Babel, join slack.babeljs.io for discussion/development and help support the project at opencollective.com/babel
npm WARN deprecated core-js@2.6.11: core-js@<3 is no longer maintained and not recommended for usage due to the number of issues. Please, upgrade your dependencies to the actual version of core-js@3.
npm WARN deprecated babel-preset-es2015@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
npm WARN deprecated babel-preset-es2017@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
npm WARN deprecated babel-preset-es2016@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
...

added 2139 packages from 833 contributors and audited 933340 packages in 55.87s
found 20 vulnerabilities (4 low, 14 moderate, 2 high)
  run `npm audit fix` to fix them, or `npm audit` for details
```

## Start the broker
```
~/repos/trellisfw/demo/trellisfw-broker npm run start
```

## Uploading demo data

1. First, connect to the oada/trellis backend.

2. Then click **Demo data** in the Main Menu. Wait for the app to settle (watch the progress bar)
<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/01_main_menu_demo_data.png">
</p>

3. Then click **Demo private data** in the Main Menu. Wait for the app to settle (watch the progress bar)
<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/02_main_menu_demo_private_data.png">
</p>

4. Refresh the App.

5. Install an **OSC** from the trusted repo.
<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/03_main_menu_install_osc.png">
</p>

<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/04_certified_repo_install_osc.png">
</p>

6. Generate a **PAC** from the recently installed OSC.
<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/05_main_window_osc_is_shown.png">
</p>

<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/06_generate_pac_flow_completed.png">
</p>

<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/06_generate_pac_flow_steps.png">
</p>

7. Refresh the app to reflect the changes.

8. Send **PAC** to the Regulator. 
<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/07_send_pac_to_regulator.png">
</p>

9. Clone the Regulator App. Npm install packages.
```
   git clone https://github.com/trellisfw/trellisfw-regulator.git
Cloning into 'trellisfw-regulator'...
remote: Enumerating objects: 228, done.
remote: Counting objects: 100% (228/228), done.
remote: Compressing objects: 100% (151/151), done.
remote: Total 228 (delta 112), reused 182 (delta 69), pack-reused 0
Receiving objects: 100% (228/228), 223.79 KiB | 4.22 MiB/s, done.
Resolving deltas: 100% (112/112), done.
```

```
  cd trellisfw-regulator                          29.01.20    14:39:30 

  ~/repos/trellisfw/demo/trellisfw-regulator     master  v0.2.0-alpha 
   npm install                                     29.01.20    14:39:36 
npm WARN deprecated popper.js@1.16.1: You can find the new Popper v2 at @popperjs/core, this package is dedicated to the legacy v1
npm WARN deprecated babel-preset-latest@6.24.1: We're super 😸  excited that you're trying to use ES2017+ syntax, but instead of making more yearly presets 😭 , Babel now has a better preset that we recommend you use instead: npm install babel-preset-env --save-dev. preset-env without options will compile ES2015+ down to ES5 just like using all the presets together and thus is more future proof. It also allows you to target specific browsers so that Babel can do less work and you can ship native ES2015+ to user 😎 ! We are also in the process of releasing v7, so please give http://babeljs.io/blog/2017/09/12/planning-for-7.0 a read and help test it out in beta! Thanks so much for using Babel 🙏, please give us a follow on Twitter @babeljs for news on Babel, join slack.babeljs.io for discussion/development and help support the project at opencollective.com/babel
npm WARN deprecated core-js@2.6.11: core-js@<3 is no longer maintained and not recommended for usage due to the number of issues. Please, upgrade your dependencies to the actual version of core-js@3.
npm WARN deprecated babel-preset-es2017@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
npm WARN deprecated babel-preset-es2016@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
npm WARN deprecated babel@6.23.0: In 6.x, the babel package has been deprecated in favor of babel-cli. Check https://opencollective.com/babel to support the Babel maintainers
npm WARN deprecated babel-preset-es2015@6.24.1: 🙌  Thanks for using Babel: we recommend using babel-preset-env now: please read babeljs.io/env to update!
npm WARN deprecated jsonwebtoken@4.2.2: Critical vulnerability fix in v5.0.0. See https://auth0.com/blog/2015/03/31/critical-vulnerabilities-in-json-web-token-libraries/
npm WARN deprecated jws@2.0.0: Security update: Versions below 3.0.0 are deprecated.

> fsevents@1.2.11 install /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/chokidar/node_modules/fsevents
> node-gyp rebuild

  SOLINK_MODULE(target) Release/.node
  CXX(target) Release/obj.target/fse/fsevents.o
  SOLINK_MODULE(target) Release/fse.node

> fsevents@1.2.11 install /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/jest-haste-map/node_modules/fsevents
> node-gyp rebuild

  SOLINK_MODULE(target) Release/.node
  CXX(target) Release/obj.target/fse/fsevents.o
  SOLINK_MODULE(target) Release/fse.node

> fsevents@1.2.11 install /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/trellisfw-pac-module/node_modules/fsevents
> node-gyp rebuild

  SOLINK_MODULE(target) Release/.node
  CXX(target) Release/obj.target/fse/fsevents.o
  SOLINK_MODULE(target) Release/fse.node

> leveldown@5.0.2 install /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/leveldown
> node-gyp-build


> core-js@2.6.11 postinstall /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon:
> https://opencollective.com/core-js
> https://www.patreon.com/zloirock

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)


> core-js-pure@3.6.4 postinstall /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/core-js-pure
> node -e "try{require('./postinstall')}catch(e){}"


> core-js@3.6.4 postinstall /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/react-app-polyfill/node_modules/core-js
> node -e "try{require('./postinstall')}catch(e){}"


> level@5.0.1 postinstall /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/level
> opencollective-postinstall || exit 0

Thank you for using level!
If you rely on this package, please consider supporting our open collective:
> https://opencollective.com/level/donate


> styled-components@4.4.1 postinstall /Users/maverickzhn/repos/trellisfw/demo/trellisfw-regulator/node_modules/styled-components
> node ./scripts/postinstall.js || exit 0

Use styled-components at work? Consider supporting our development efforts at https://opencollective.com/styled-components
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN grunt-parallel@0.5.1 requires a peer of grunt@>=0.4.0 but none is installed. You must install peer dependencies yourself.
npm WARN ts-pnp@1.1.4 requires a peer of typescript@* but none is installed. You must install peer dependencies yourself.
npm WARN tsutils@3.17.1 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dependencies yourself.
npm WARN postcss-browser-comments@2.0.0 requires a peer of browserslist@^4 but none is installed. You must install peer dependencies yourself.

added 2222 packages from 832 contributors and audited 942223 packages in 60.177s
found 21 vulnerabilities (5 low, 14 moderate, 2 high)
  run `npm audit fix` to fix them, or `npm audit` for details
```

```
npm run start
```

<p align="center">
  <img height="300" src="https://raw.githubusercontent.com/trellisfw/trellisfw-broker/master/assets/images/demo_prep/08_regulator_app.png">
</p>

10. Reset cache, refresh all apps. At this point, all necessary endpoints (resources) in the backend are created. The app is ready for demo and watches are in place. 






