# Xors3D commands: Images

33 of 33 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xAutoMidHandle(state%)` | implemented |
| `xCopyImage%(image%)` | implemented |
| `xCreateImage%(width%, height%, frame% = 1)` | implemented |
| `xDrawBlock(image%, x#, y#, frame% = 0)` | implemented |
| `xDrawBlockRect(image%, x#, y#, rectx#, recty#, rectWidth#, rectHeight#, frame% = 0)` | implemented |
| `xDrawImage(image%, x#, y#, frame% = 0)` | implemented |
| `xDrawImageRect(image%, x#, y#, rectx#, recty#, rectWidth#, rectHeight#, frame% = 0)` | implemented |
| `xFreeImage(image%)` | implemented |
| `xGrabImage(image%, x%, y%, frame% = 0)` | implemented |
| `xHandleImage(image%, x#, y#)` | implemented |
| `xImageActualHeight%(image%)` | implemented |
| `xImageActualWidth%(image%)` | implemented |
| `xImageAlpha(image%, alpha#)` | implemented |
| `xImageAngle#(image%)` | implemented |
| `xImageBuffer%(image%, frame% = 0)` | implemented |
| `xImageColor(image%, red%, green%, blue%)` | implemented |
| `xImageHeight%(image%)` | implemented |
| `xImageRectCollide%(image%, x%, y%, frame%, rectx%, recty%, rectWidth%, rectHeight%)` | implemented |
| `xImageRectOverlap%(image%, x#, y#, rectx#, recty#, rectWidth#, rectHeight#)` | implemented |
| `xImagesCollide%(image1%, x1%, y1%, frame1%, image2%, x2%, y2%, frame2%)` | implemented |
| `xImagesOverlap%(image1%, x1#, y1#, image2%, x2#, y2#)` | implemented |
| `xImageWidth%(image%)` | implemented |
| `xImageXHandle%(image%)` | implemented |
| `xImageYHandle%(image%)` | implemented |
| `xLoadAnimImage%(path$, width%, height%, startFrame%, frames%)` | implemented |
| `xLoadImage%(path$)` | implemented |
| `xMaskImage(image%, red%, green%, blue%)` | implemented |
| `xMidHandle(image%)` | implemented |
| `xResizeImage(image%, width#, height#)` | implemented |
| `xRotateImage(image%, angle#)` | implemented |
| `xSaveImage(image%, path$, frame% = 0)` | implemented |
| `xScaleImage(image%, x#, y#)` | implemented |
| `xTileImage(image%, x#, y#, frame% = 0)` | implemented |
