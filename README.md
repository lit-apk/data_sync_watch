
# Data Sync Watch App

## Desc

Vela companion app for the android app in [`../data_sync`](https://github.com/lit-apk/data_sync).

i.e. this is the client (reader).

## Quick Start for Vela App

### 1. dev

```
npm install
npm run start
```

### 2. build

```
npm run build
npm run release
```

Android APK and Vela RPK must use the same package name and cert. ref [`docs/signing.md`](docs/signing.md) for introductions about cert setup, convertion and verification。

### 4. Tools for code format
Tool for formating code helps developers to verify formats of code and commit message
before `git commit`.

> You must set up git before using it.

macOS or Linux
```
sh husky.sh
```

windows
```
./husky.sh
```


## Learn More

ref [official document](https://iot.mi.com/vela/quickapp/en/) to get familiar with and learn about vela quickapp.

