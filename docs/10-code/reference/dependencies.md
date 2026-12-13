# Dependency inventory

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Dependency inventory
← [Collections and indexes](collections-and-indexes.md)  ·  [Environment variables: names and who reads them](environment-variables.md) →
<!-- nav:end -->

Every declared third-party dependency of the in-scope code: backend, Lambda images, TestOps and the mobile app, with version constraints as written.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Use this page to see what the system is built from. Why the main choices were made is in [tech stack](../../00-overview/tech-stack.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/reference/dependencies/purposea-1-dark.svg">
  <img alt="Diagram: Requirements files → Docker images: backend + Lambdas → Package → Mobile bundle" src="../../../assets/pages/10-code/reference/dependencies/purposea-1-light.svg" width="100%">
</picture>

## Summary

| Component | Declared | Unpinned |
|---|---|---|
| Backend | 30 | 27 |
| Lambda: account_operations | 3 | 3 |
| Lambda: compress-validation | 12 | 8 |
| Lambda: faceoff_win_check | 3 | 3 |
| Lambda: tournament_handle | 3 | 3 |
| TestOps backend | 10 | 0 |
| Mobile app (runtime) | 87 | 0 |
| Mobile app (development) | 21 | 0 |
| TestOps frontend | 4 | 0 |

## Backend (30)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`boto3`](https://pypi.org/project/boto3/) | unpinned | [site](https://github.com/boto/boto3) |
| [`authlib`](https://pypi.org/project/authlib/) | unpinned | [site](https://docs.authlib.org/) |
| [`redis`](https://pypi.org/project/redis/) | unpinned | [site](https://github.com/redis/redis-py) |
| [`gunicorn`](https://pypi.org/project/gunicorn/) | `==22.0.0` | [site](https://gunicorn.org) |
| [`setuptools`](https://pypi.org/project/setuptools/) | `>=65.0.0` | [site](https://setuptools.pypa.io/) |
| [`gevent`](https://pypi.org/project/gevent/) | unpinned | [site](http://www.gevent.org/) |
| [`requests`](https://pypi.org/project/requests/) | unpinned | [site](https://requests.readthedocs.io) |
| [`werkzeug`](https://pypi.org/project/werkzeug/) | unpinned | [site](https://werkzeug.palletsprojects.com/) |
| [`apscheduler`](https://pypi.org/project/apscheduler/) | unpinned | [site](https://apscheduler.readthedocs.io/en/3.x/) |
| [`flask-jwt-extended`](https://pypi.org/project/flask-jwt-extended/) | unpinned | [site](https://github.com/vimalloc/flask-jwt-extended) |
| [`firebase_admin`](https://pypi.org/project/firebase_admin/) | unpinned | [site](https://firebase.google.com/docs/admin/setup/) |
| [`flask-socketio`](https://pypi.org/project/flask-socketio/) | unpinned | [site](https://code.miguelgrinberg.com/miguelgrinberg/flask-socketio) |
| [`eventlet`](https://pypi.org/project/eventlet/) | unpinned | [site](https://github.com/eventlet/eventlet) |
| [`celery`](https://pypi.org/project/celery/) | unpinned | [site](https://docs.celeryq.dev/) |
| [`pymongo`](https://pypi.org/project/pymongo/) | unpinned | [site](https://www.mongodb.org) |
| [`bcrypt`](https://pypi.org/project/bcrypt/) | unpinned | [site](https://github.com/pyca/bcrypt/) |
| [`onesignal-python-api`](https://pypi.org/project/onesignal-python-api/) | unpinned | [site](https://github.com/OneSignal/onesignal-python-api) |
| [`slowapi`](https://pypi.org/project/slowapi/) | unpinned | [site](https://github.com/laurents/slowapi) |
| [`fastapi`](https://pypi.org/project/fastapi/) | unpinned | [site](https://github.com/fastapi/fastapi) |
| [`starlette`](https://pypi.org/project/starlette/) | unpinned | [site](https://github.com/Kludex/starlette) |
| [`fastapi-limiter`](https://pypi.org/project/fastapi-limiter/) | `==0.1.5` | [site](https://github.com/long2ice/fastapi-limiter) |
| [`uvicorn`](https://pypi.org/project/uvicorn/) | unpinned | [site](https://uvicorn.dev/) |
| [`python-jose`](https://pypi.org/project/python-jose/) | unpinned | [site](http://github.com/mpdavis/python-jose) |
| [`python-multipart`](https://pypi.org/project/python-multipart/) | unpinned | [site](https://github.com/Kludex/python-multipart) |
| [`motor`](https://pypi.org/project/motor/) | unpinned | [site](https://www.mongodb.org) |
| [`python-dotenv`](https://pypi.org/project/python-dotenv/) | unpinned | [site](https://github.com/theskumar/python-dotenv) |
| [`pydantic-settings`](https://pypi.org/project/pydantic-settings/) | unpinned | [site](https://github.com/pydantic/pydantic-settings) |
| [`httpx`](https://pypi.org/project/httpx/) | unpinned | [site](https://github.com/encode/httpx) |
| [`cryptography`](https://pypi.org/project/cryptography/) | unpinned | [site](https://github.com/pyca/cryptography) |
| [`email-validator`](https://pypi.org/project/email-validator/) | unpinned | [site](https://github.com/JoshData/python-email-validator) |

## Lambda: account_operations (3)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`boto3`](https://pypi.org/project/boto3/) | unpinned | [site](https://github.com/boto/boto3) |
| [`certifi`](https://pypi.org/project/certifi/) | unpinned | [site](https://github.com/certifi/python-certifi) |
| [`pymongo`](https://pypi.org/project/pymongo/) | unpinned | [site](https://www.mongodb.org) |

## Lambda: compress-validation (12)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`boto3`](https://pypi.org/project/boto3/) | unpinned | [site](https://github.com/boto/boto3) |
| [`pymongo[srv]`](https://pypi.org/project/pymongo/) | unpinned | [site](https://www.mongodb.org) |
| [`certifi`](https://pypi.org/project/certifi/) | unpinned | [site](https://github.com/certifi/python-certifi) |
| [`numpy`](https://pypi.org/project/numpy/) | `<2` | [site](https://numpy.org) |
| [`pandas`](https://pypi.org/project/pandas/) | `<2.2` | [site](https://pandas.pydata.org) |
| [`Pillow`](https://pypi.org/project/Pillow/) | unpinned | [site](https://python-pillow.org) |
| [`pillow-heif`](https://pypi.org/project/pillow-heif/) | unpinned | [site](https://github.com/bigcat88/pillow_heif) |
| [`opencv-python-headless`](https://pypi.org/project/opencv-python-headless/) | `==4.7.0.72` | [site](https://github.com/opencv/opencv-python) |
| [`ffmpeg-python`](https://pypi.org/project/ffmpeg-python/) | unpinned | [site](https://github.com/kkroening/ffmpeg-python) |
| [`nudenet`](https://pypi.org/project/nudenet/) | `>=3.4.2` | [site](https://github.com/notAI-tech/nudenet) |
| [`requests`](https://pypi.org/project/requests/) | unpinned | [site](https://requests.readthedocs.io) |
| [`bcrypt`](https://pypi.org/project/bcrypt/) | unpinned | [site](https://github.com/pyca/bcrypt/) |

## <img src="../../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Lambda: faceoff_win_check (3)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`pymongo`](https://pypi.org/project/pymongo/) | unpinned | [site](https://www.mongodb.org) |
| [`certifi`](https://pypi.org/project/certifi/) | unpinned | [site](https://github.com/certifi/python-certifi) |
| [`requests`](https://pypi.org/project/requests/) | unpinned | [site](https://requests.readthedocs.io) |

## Lambda: tournament_handle (3)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`pymongo`](https://pypi.org/project/pymongo/) | unpinned | [site](https://www.mongodb.org) |
| [`certifi`](https://pypi.org/project/certifi/) | unpinned | [site](https://github.com/certifi/python-certifi) |
| [`requests`](https://pypi.org/project/requests/) | unpinned | [site](https://requests.readthedocs.io) |

## <img src="../../../assets/icons/circle-check.svg" width="22" height="22" align="top"> TestOps backend (10)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`fastapi`](https://pypi.org/project/fastapi/) | `==0.116.1` | [site](https://github.com/fastapi/fastapi) |
| [`uvicorn[standard]`](https://pypi.org/project/uvicorn/) | `==0.35.0` | [site](https://uvicorn.dev/) |
| [`httpx`](https://pypi.org/project/httpx/) | `==0.28.1` | [site](https://github.com/encode/httpx) |
| [`pydantic`](https://pypi.org/project/pydantic/) | `==2.11.7` | [site](https://github.com/pydantic/pydantic) |
| [`pymongo`](https://pypi.org/project/pymongo/) | `==4.13.2` | [site](https://www.mongodb.org) |
| [`redis`](https://pypi.org/project/redis/) | `==6.2.0` | [site](https://github.com/redis/redis-py) |
| [`boto3`](https://pypi.org/project/boto3/) | `==1.39.13` | [site](https://github.com/boto/boto3) |
| [`cryptography`](https://pypi.org/project/cryptography/) | `==45.0.5` | [site](https://github.com/pyca/cryptography) |
| [`python-multipart`](https://pypi.org/project/python-multipart/) | `==0.0.20` | [site](https://github.com/Kludex/python-multipart) |
| [`bcrypt`](https://pypi.org/project/bcrypt/) | `==4.2.1` | [site](https://github.com/pyca/bcrypt/) |

## Mobile app, runtime (87)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`@devvie/bottom-sheet`](https://www.npmjs.com/package/@devvie/bottom-sheet) | `^0.4.3` | [site](https://github.com/stanleyugwu/react-native-bottom-sheet#readme) |
| [`@gorhom/bottom-sheet`](https://www.npmjs.com/package/@gorhom/bottom-sheet) | `^5.2.13` | [site](https://gorhom.dev/react-native-bottom-sheet/) |
| [`@gorhom/portal`](https://www.npmjs.com/package/@gorhom/portal) | `^1.0.14` | [site](https://github.com/gorhom/react-native-portal#readme) |
| [`@invertase/react-native-apple-authentication`](https://www.npmjs.com/package/@invertase/react-native-apple-authentication) | `^2.4.0` | [site](https://github.com/invertase/react-native-apple-authentication) |
| [`@react-native-async-storage/async-storage`](https://www.npmjs.com/package/@react-native-async-storage/async-storage) | `^2.1.1` | [site](https://github.com/react-native-async-storage/async-storage#readme) |
| [`@react-native-camera-roll/camera-roll`](https://www.npmjs.com/package/@react-native-camera-roll/camera-roll) | `^7.10.0` | [site](https://github.com/react-native-cameraroll/react-native-cameraroll#readme) |
| [`@react-native-clipboard/clipboard`](https://www.npmjs.com/package/@react-native-clipboard/clipboard) | `^1.16.3` | [site](https://github.com/react-native-clipboard/clipboard#readme) |
| [`@react-native-community/blur`](https://www.npmjs.com/package/@react-native-community/blur) | `^4.4.1` | [site](https://github.com/react-native-community/react-native-blur) |
| [`@react-native-community/netinfo`](https://www.npmjs.com/package/@react-native-community/netinfo) | `^11.4.1` | [site](https://github.com/react-native-netinfo/react-native-netinfo#readme) |
| [`@react-native-documents/picker`](https://www.npmjs.com/package/@react-native-documents/picker) | `^10.1.5` | [site](https://github.com/react-native-documents/document-picker#readme) |
| [`@react-native-google-signin/google-signin`](https://www.npmjs.com/package/@react-native-google-signin/google-signin) | `^13.2.0` | [site](https://github.com/react-native-google-signin/google-signin#readme) |
| [`@react-native-masked-view/masked-view`](https://www.npmjs.com/package/@react-native-masked-view/masked-view) | `^0.3.2` | [site](https://github.com/react-native-masked-view/masked-view#readme) |
| [`@react-navigation/bottom-tabs`](https://www.npmjs.com/package/@react-navigation/bottom-tabs) | `^7.3.12` | [site](https://github.com/react-navigation/react-navigation#readme) |
| [`@react-navigation/drawer`](https://www.npmjs.com/package/@react-navigation/drawer) | `^7.5.8` | [site](https://reactnavigation.org/docs/drawer-navigator/) |
| [`@react-navigation/native`](https://www.npmjs.com/package/@react-navigation/native) | `^7.2.3` | [site](https://reactnavigation.org) |
| [`@react-navigation/native-stack`](https://www.npmjs.com/package/@react-navigation/native-stack) | `^7.14.13` | [site](https://github.com/software-mansion/react-native-screens#readme) |
| [`@react-navigation/stack`](https://www.npmjs.com/package/@react-navigation/stack) | `^7.3.1` | [site](https://reactnavigation.org/docs/stack-navigator/) |
| [`@shopify/flash-list`](https://www.npmjs.com/package/@shopify/flash-list) | `^1.8.3` | [site](https://shopify.github.io/flash-list/) |
| [`@swan-io/react-native-browser`](https://www.npmjs.com/package/@swan-io/react-native-browser) | `^1.0.0` | [site](https://github.com/swan-io/react-native-browser) |
| [`@tanstack/react-query`](https://www.npmjs.com/package/@tanstack/react-query) | `^5.100.9` | [site](https://tanstack.com/query) |
| [`axios`](https://www.npmjs.com/package/axios) | `^1.8.3` | [site](https://axios-http.com) |
| [`crypto-js`](https://www.npmjs.com/package/crypto-js) | `^4.2.0` | [site](http://github.com/brix/crypto-js) |
| [`curved-bottom-navigation-bar`](https://www.npmjs.com/package/curved-bottom-navigation-bar) | `^2.0.5` | [site](https://github.com/MasonLe2497/curved-bottom-navigation-bar#readme) |
| [`dayjs`](https://www.npmjs.com/package/dayjs) | `^1.11.13` | [site](https://day.js.org) |
| [`hermes-engine`](https://www.npmjs.com/package/hermes-engine) | `^0.11.0` | [site](https://github.com/facebook/hermes) |
| [`jwt-decode`](https://www.npmjs.com/package/jwt-decode) | `^4.0.0` | [site](https://github.com/auth0/jwt-decode#readme) |
| [`lottie-react-native`](https://www.npmjs.com/package/lottie-react-native) | `^7.3.4` | [site](https://airbnb.io/lottie/#/react-native) |
| [`react`](https://www.npmjs.com/package/react) | `18.3.1` | [site](https://react.dev/) |
| [`react-fancy-qrcode`](https://www.npmjs.com/package/react-fancy-qrcode) | `^1.0.4` | [site](https://github.com/jgillick/react-fancy-qrcode#readme) |
| [`react-native`](https://www.npmjs.com/package/react-native) | `0.77.1` | [site](https://reactnative.dev/) |
| [`react-native-animated-spinkit`](https://www.npmjs.com/package/react-native-animated-spinkit) | `^1.5.2` | [site](https://github.com/tienphaw/react-native-animated-spinkit#readme) |
| [`react-native-app-auth`](https://www.npmjs.com/package/react-native-app-auth) | `^8.4.1` | [site](https://github.com/FormidableLabs/react-native-app-auth) |
| [`react-native-background-fetch`](https://www.npmjs.com/package/react-native-background-fetch) | `^4.2.8` | [site](https://github.com/transistorsoft/react-native-background-fetch) |
| [`react-native-background-upload`](https://www.npmjs.com/package/react-native-background-upload) | `^6.6.0` | [site](https://github.com/Vydia/react-native-background-upload#readme) |
| [`react-native-blob-util`](https://www.npmjs.com/package/react-native-blob-util) | `^0.23.2` | [site](https://github.com/RonRadtke/react-native-blob-util#readme) |
| [`react-native-collapsible`](https://www.npmjs.com/package/react-native-collapsible) | `^1.6.2` | [site](https://github.com/oblador/react-native-collapsible) |
| [`react-native-copilot`](https://www.npmjs.com/package/react-native-copilot) | `^3.3.3` | [site](https://github.com/mohebifar/react-native-copilot#readme) |
| [`react-native-device-info`](https://www.npmjs.com/package/react-native-device-info) | `^14.0.4` | [site](https://github.com/react-native-device-info/react-native-device-info#readme) |
| [`react-native-drawer-layout`](https://www.npmjs.com/package/react-native-drawer-layout) | `^4.1.13` | [site](https://reactnavigation.org/docs/drawer-layout/) |
| [`react-native-fade`](https://www.npmjs.com/package/react-native-fade) | `^2.1.1` | [site](https://github.com/jonsamp/react-native-fade#readme) |
| [`react-native-fast-image`](https://www.npmjs.com/package/react-native-fast-image) | `^8.6.3` | [site](https://github.com/DylanVann/react-native-fast-image#readme) |
| [`react-native-fbsdk-next`](https://www.npmjs.com/package/react-native-fbsdk-next) | `^13.4.3` | [site](https://github.com/thebergamo/react-native-fbsdk-next/) |
| [`react-native-floating-label-input`](https://www.npmjs.com/package/react-native-floating-label-input) | `^1.4.3` | [site](https://github.com/Cnilton/react-native-floating-label-input#readme) |
| [`react-native-fs`](https://www.npmjs.com/package/react-native-fs) | `^2.20.0` | [site](https://github.com/itinance/react-native-fs#readme) |
| [`react-native-gesture-handler`](https://www.npmjs.com/package/react-native-gesture-handler) | `^2.31.2` | [site](https://docs.swmansion.com/react-native-gesture-handler/) |
| [`react-native-get-random-values`](https://www.npmjs.com/package/react-native-get-random-values) | `^1.11.0` | [site](https://github.com/LinusU/react-native-get-random-values#readme) |
| [`react-native-image-picker`](https://www.npmjs.com/package/react-native-image-picker) | `^8.0.0` | [site](https://github.com/react-native-image-picker/react-native-image-picker) |
| [`react-native-keyboard-aware-scroll-view`](https://www.npmjs.com/package/react-native-keyboard-aware-scroll-view) | `^0.9.5` | [site](https://github.com/APSL/react-native-keyboard-aware-scroll-view#readme) |
| [`react-native-keychain`](https://www.npmjs.com/package/react-native-keychain) | `^10.0.0` | [site](https://oblador.github.io/react-native-keychain) |
| [`react-native-linear-gradient`](https://www.npmjs.com/package/react-native-linear-gradient) | `^2.8.3` | [site](https://github.com/react-native-linear-gradient/react-native-linear-gradient#readme) |
| [`react-native-masonry-grid`](https://www.npmjs.com/package/react-native-masonry-grid) | `^0.0.3` | [site](https://github.com/nomi9995/react-native-masonry-grid#readme) |
| [`react-native-onboarding-swiper`](https://www.npmjs.com/package/react-native-onboarding-swiper) | `^1.3.0` | [site](https://github.com/jfilter/react-native-onboarding-swiper#readme) |
| [`react-native-onesignal`](https://www.npmjs.com/package/react-native-onesignal) | `^5.2.13` | [site](https://github.com/OneSignal/react-native-onesignal#readme) |
| [`react-native-pager-view`](https://www.npmjs.com/package/react-native-pager-view) | `^8.0.1` | [site](https://github.com/callstack/react-native-pager-view#readme) |
| [`react-native-permissions`](https://www.npmjs.com/package/react-native-permissions) | `^5.2.5` | [site](https://github.com/zoontek/react-native-permissions#readme) |
| [`react-native-pie-chart`](https://www.npmjs.com/package/react-native-pie-chart) | `^4.0.1` | [site](https://github.com/aidin36/react-native-pie-chart#readme) |
| [`react-native-portalize`](https://www.npmjs.com/package/react-native-portalize) | `^1.0.7` | [site](https://github.com/jeremybarbet/react-native-portalize#readme) |
| [`react-native-progress`](https://www.npmjs.com/package/react-native-progress) | `^5.0.1` | [site](https://github.com/oblador/react-native-progress) |
| [`react-native-reanimated`](https://www.npmjs.com/package/react-native-reanimated) | `^3.16.7` | [site](https://docs.swmansion.com/react-native-reanimated) |
| [`react-native-reanimated-carousel`](https://www.npmjs.com/package/react-native-reanimated-carousel) | `^4.0.2` | [site](https://rn-carousel.dev/) |
| [`react-native-reanimated-skeleton`](https://www.npmjs.com/package/react-native-reanimated-skeleton) | `^1.6.0` | [site](https://marcuzgabriel.github.io/react-native-reanimated-skeleton/) |
| [`react-native-reels-list`](https://www.npmjs.com/package/react-native-reels-list) | `^1.0.5` | [site](https://github.com/Simranjit1080/react-native-reels-list#readme) |
| [`react-native-restart`](https://www.npmjs.com/package/react-native-restart) | `^0.0.27` | [site](https://github.com/avishayil/react-native-restart#readme) |
| [`react-native-safe-area-context`](https://www.npmjs.com/package/react-native-safe-area-context) | `^5.7.0` | [site](https://github.com/AppAndFlow/react-native-safe-area-context#readme) |
| [`react-native-screens`](https://www.npmjs.com/package/react-native-screens) | `^4.5.0` | [site](https://github.com/software-mansion/react-native-screens#readme) |
| [`react-native-share`](https://www.npmjs.com/package/react-native-share) | `^12.2.4` | [site](https://react-native-share.github.io/react-native-share/) |
| [`react-native-sound-player`](https://www.npmjs.com/package/react-native-sound-player) | `^0.14.5` | [site](https://github.com/johnsonsu/react-native-sound-player#readme) |
| [`react-native-svg`](https://www.npmjs.com/package/react-native-svg) | `^15.12.0` | [site](https://github.com/software-mansion/react-native-svg) |
| [`react-native-switch`](https://www.npmjs.com/package/react-native-switch) | `^1.5.1` | [site](https://github.com/shahen94/react-native-switch#readme) |
| [`react-native-toast-message`](https://www.npmjs.com/package/react-native-toast-message) | `^2.3.2` | [site](https://github.com/calintamas/react-native-toast-message#readme) |
| [`react-native-trimmer`](https://www.npmjs.com/package/react-native-trimmer) | `^1.1.1` | [site](https://github.com/repodio/react-native-trimmer#readme) |
| [`react-native-url-polyfill`](https://www.npmjs.com/package/react-native-url-polyfill) | `^2.0.0` | [site](https://github.com/charpeni/react-native-url-polyfill) |
| [`react-native-vector-icons`](https://www.npmjs.com/package/react-native-vector-icons) | `^10.2.0` | [site](https://github.com/oblador/react-native-vector-icons) |
| [`react-native-video`](https://www.npmjs.com/package/react-native-video) | `^6.19.2` | [site](https://docs.thewidlarzgroup.com/react-native-video/) |
| [`react-native-video-player`](https://www.npmjs.com/package/react-native-video-player) | `^0.16.2` | [site](https://docs.thewidlarzgroup.com/react-native-video-player/) |
| [`react-native-video-trim`](https://www.npmjs.com/package/react-native-video-trim) | `^5.0.2` | [site](https://maitrungduc1410.github.io/react-native-video-trim/) |
| [`react-native-video-trimmer-ui`](https://www.npmjs.com/package/react-native-video-trimmer-ui) | `^0.3.6` | [site](https://github.com/techbyvj/react-native-video-trimmer#readme) |
| [`react-native-view-shot`](https://www.npmjs.com/package/react-native-view-shot) | `^4.0.3` | [site](https://github.com/gre/react-native-view-shot) |
| [`react-native-vision-camera`](https://www.npmjs.com/package/react-native-vision-camera) | `^4.7.1` | [site](https://visioncamera.margelo.com) |
| [`react-native-webview`](https://www.npmjs.com/package/react-native-webview) | `^13.16.1` | [site](https://github.com/react-native-webview/react-native-webview#readme) |
| [`react-native-worklets`](https://www.npmjs.com/package/react-native-worklets) | `^0.4.1` | [site](https://docs.swmansion.com/react-native-worklets) |
| [`react-native-youtube-iframe`](https://www.npmjs.com/package/react-native-youtube-iframe) | `^2.4.1` | [site](https://lonelycpp.github.io/react-native-youtube-iframe/) |
| [`react-navigation`](https://www.npmjs.com/package/react-navigation) | `^5.0.0` | [site](https://github.com/react-navigation/react-navigation#readme) |
| [`react-navigation-shared-element`](https://www.npmjs.com/package/react-navigation-shared-element) | `^3.1.3` | [site](https://github.com/IjzerenHein/react-navigation-shared-element#readme) |
| [`socket.io-client`](https://www.npmjs.com/package/socket.io-client) | `^4.8.1` | [site](https://github.com/socketio/socket.io/tree/main/packages/socket.io-client#readme) |
| [`url-parse`](https://www.npmjs.com/package/url-parse) | `^1.5.10` | [site](https://github.com/unshiftio/url-parse#readme) |
| [`zustand`](https://www.npmjs.com/package/zustand) | `^5.0.13` | [site](https://github.com/pmndrs/zustand) |

## Mobile app, development (21)

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`@babel/core`](https://www.npmjs.com/package/@babel/core) | `^7.25.2` | [site](https://babel.dev/docs/en/next/babel-core) |
| [`@babel/preset-env`](https://www.npmjs.com/package/@babel/preset-env) | `^7.25.3` | [site](https://babel.dev/docs/en/next/babel-preset-env) |
| [`@babel/runtime`](https://www.npmjs.com/package/@babel/runtime) | `^7.25.0` | [site](https://babel.dev/docs/en/next/babel-runtime) |
| [`@react-native-community/cli`](https://www.npmjs.com/package/@react-native-community/cli) | `^15.0.1` | [site](https://github.com/react-native-community/cli/tree/main/packages/cli) |
| [`@react-native-community/cli-platform-android`](https://www.npmjs.com/package/@react-native-community/cli-platform-android) | `15.0.1` | [site](https://github.com/react-native-community/cli/tree/main/packages/cli-platform-android) |
| [`@react-native-community/cli-platform-ios`](https://www.npmjs.com/package/@react-native-community/cli-platform-ios) | `15.0.1` | [site](https://github.com/react-native-community/cli/tree/main/packages/cli-platform-ios) |
| [`@react-native/babel-preset`](https://www.npmjs.com/package/@react-native/babel-preset) | `0.77.1` | [site](https://github.com/react/react-native#readme) |
| [`@react-native/eslint-config`](https://www.npmjs.com/package/@react-native/eslint-config) | `0.77.1` | [site](https://github.com/react/react-native/tree/HEAD/packages/eslint-config-react-native#readme) |
| [`@react-native/gradle-plugin`](https://www.npmjs.com/package/@react-native/gradle-plugin) | `0.77.1` | [site](https://github.com/react/react-native/tree/HEAD/packages/gradle-plugin#readme) |
| [`@react-native/metro-config`](https://www.npmjs.com/package/@react-native/metro-config) | `0.77.1` | [site](https://github.com/react/react-native/tree/HEAD/packages/metro-config#readme) |
| [`@react-native/typescript-config`](https://www.npmjs.com/package/@react-native/typescript-config) | `0.77.1` | [site](https://github.com/react/react-native/tree/HEAD/packages/typescript-config#readme) |
| [`@types/crypto-js`](https://www.npmjs.com/package/@types/crypto-js) | `^4.2.2` | [site](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/crypto-js) |
| [`@types/jest`](https://www.npmjs.com/package/@types/jest) | `^29.5.13` | [site](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/jest) |
| [`@types/react`](https://www.npmjs.com/package/@types/react) | `^18.2.6` | [site](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react) |
| [`@types/react-native-get-random-values`](https://www.npmjs.com/package/@types/react-native-get-random-values) | `^1.8.2` | [site](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react-native-get-random-values) |
| [`@types/react-test-renderer`](https://www.npmjs.com/package/@types/react-test-renderer) | `^18.0.0` | [site](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react-test-renderer) |
| [`eslint`](https://www.npmjs.com/package/eslint) | `^8.19.0` | [site](https://eslint.org) |
| [`jest`](https://www.npmjs.com/package/jest) | `^29.6.3` | [site](https://jestjs.io/) |
| [`prettier`](https://www.npmjs.com/package/prettier) | `2.8.8` | [site](https://prettier.io) |
| [`react-test-renderer`](https://www.npmjs.com/package/react-test-renderer) | `18.3.1` | [site](https://react.dev/) |
| [`typescript`](https://www.npmjs.com/package/typescript) | `5.0.4` | [site](https://www.typescriptlang.org/) |

## <img src="../../../assets/icons/circle-check.svg" width="22" height="22" align="top"> TestOps frontend

| Package (registry) | Constraint | Official site or repository |
|---|---|---|
| [`react`](https://www.npmjs.com/package/react) | `^18.3.1` | [site](https://react.dev/) |
| [`react-dom`](https://www.npmjs.com/package/react-dom) | `^18.3.1` | [site](https://react.dev/) |
| [`@vitejs/plugin-react`](https://www.npmjs.com/package/@vitejs/plugin-react) | `^4.7.0` | [site](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react#readme) |
| [`vite`](https://www.npmjs.com/package/vite) | `^5.4.19` | [site](https://vite.dev) |

## How this page was produced

Read from the requirement files and package files as written. Each package name links to its public registry page (PyPI or npm); the links were generated from the names, not individually opened. Nothing was installed or resolved.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

Constraints are intent, not what was deployed: unpinned or range constraints resolve at build time. Known vulnerabilities are not assessed here. The mobile page lists which declared packages the app code never imports ([build, release and tests](../mobile/build-release-tests.md)).

<!-- related:start -->
---
## Related documents

**Code reference**
- [Connection map](../connection-map.md)
- [Map 1: libraries and modules](../maps/1-libraries-and-modules.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Mobile: build configuration, scripts, patches and tests](../mobile/build-release-tests.md)
- [Collections and indexes](collections-and-indexes.md)
- [Environment variables: names and who reads them](environment-variables.md)

**Overview**
- [Tech stack, and why](../../00-overview/tech-stack.md)

<!-- related:end -->
