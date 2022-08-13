## Parsers

For any of the parsers (Lomando, Markiplier, Tsukihime) simply run the main parser script. Depending on what functions are in the main this might have effects but utlimately they should all have a network.json or another type of json output.

## Electron-UI

First obtain the leveled_tree.json which is needed in the server by running [```nscript_parser.py```](https://github.com/Samyuth/LomandoCrawler/blob/main/Tsukihime/nscript_parser.py):

To run the actual application application you must first start the server by simply starting the server script (you may need to configure the flask env variable in the shell):
```
python server.py
```

On another terminal start the electron application by typing:
```
npm run dev
```

## Node-UI

First obtain the ```network.json``` file by running [```youtube.py```](https://github.com/Samyuth/LomandoCrawler/blob/main/Markiplier/youtube.py)

Start the application server using:
```
node server.js
```

To see the application check localhost 3000