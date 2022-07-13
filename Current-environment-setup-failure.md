chrisxkeith@2018-ck-nuc:/mnt/c/Users/chris/Documents/Github/usdr-gost/packages/server$ yarn db:migrate  
yarn run v1.22.19  
$ npx knex migrate:latest  
Using environment: development  
password authentication failed for user "chrisxkeith"  
error: password authentication failed for user "chrisxkeith"  
    at Parser.parseErrorMessage (/mnt/c/Users/chris/Documents/Github/usdr-gost/node_modules/pg-protocol/dist/parser.js:287:98)  
    at Parser.handlePacket (/mnt/c/Users/chris/Documents/Github/usdr-gost/node_modules/pg-protocol/dist/parser.js:126:29)  
    at Parser.parse (/mnt/c/Users/chris/Documents/Github/usdr-gost/node_modules/pg-protocol/dist/parser.js:39:38)  
    at Socket.<anonymous> (/mnt/c/Users/chris/Documents/Github/usdr-gost/node_modules/pg-protocol/dist/index.js:11:42)  
    at Socket.emit (events.js:400:28)  
    at addChunk (internal/streams/readable.js:293:12)  
    at readableAddChunk (internal/streams/readable.js:267:9)  
    at Socket.Readable.push (internal/streams/readable.js:206:10)  
    at TCP.onStreamRead (internal/stream_base_commons.js:188:23  
error Command failed with exit code 1.  
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.  