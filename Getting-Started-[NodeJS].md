## Prerequisites
- Java 8 or above
- Node 8 or above

## Installation

```bash
npm install -g fakerio
```

See help

```bash
fakerio --help
```

```bash
usage: fakerio [-options] [args...]
  -v | --version    specify faker version. Default is current
  -s | --source     path to source folder
  -p | --port       specify port
  -w | --watch      enable source watching
  -h | --help       show usage
  version           show current faker version
  install           install a specific version
  upgrade           upgrade to latest version


Example:
       fakerio -s ./mocks -p 3030
       fakerio -s ./mocks --watch
       fakerio install -v 2.1.2
       fakerio upgrade
       fakerio version
```

## Getting Started

Follow the guide [here](https://github.com/dotronglong/faker/wiki/Getting-Started-%5BJRE%5D#getting-started)

<img width="1006" alt="Screenshot 2020-02-17 at 9 26 38 PM" src="https://user-images.githubusercontent.com/6072939/74739751-7d5b6300-5294-11ea-99d8-322e13e69982.png">