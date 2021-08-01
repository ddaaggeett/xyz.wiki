## developer overview

- copy and rename `config_example.js` to `config.js` with your:
  - google `webClientId`
  - google `webClientSecret`
  - google `androidClientId`
  - `serverIP` ie: 192.168.0.1
  - `socketPort` ie: 4000
  - `expressPort` ie: 4005

install dependencies: `$ npm i`<br />
start database: `$ rethinkdb` view at [http://localhost:8080/](http://localhost:8080/)<br />
start server: `$ npm run server`<br />
mobile app: `$ npm start` view with the [expo Go app](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=en_US&gl=US)<br />
web app: `$ npm run web` or `npm start` then hit `w`<br />

### external dependency packages

- [ffmpeg](https://ffmpeg.org/download.html#build-linux)
- [youtube-dl](https://ytdl-org.github.io/youtube-dl/download.html)
- [rethinkDB](https://rethinkdb.com/docs/install/)

### developed with
- node.js v14.15.3
- npm v7.7.6

### [current issues](https://github.com/ddaaggeett/clipper/issues)
