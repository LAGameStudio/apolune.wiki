MyFirstWindow.h was created in the [GraphicsAddict](https://www.youtube.com/channel/UCx4VN8ihUqiredLoMe4rtNg) video about "Intro to GLWindow" introductory lesson.  [Check out the video!](https://www.youtube.com/channel/UCx4VN8ihUqiredLoMe4rtNg/videos)
```cpp
#pragma once

#include "Art.h"
#include "GLWindow.h"

class MyFirstWindow : public GLWindow {
public:

 void Init() {
  Fullscreen();
  background.Pick(black);
 }

 ZIndexed<Cartesian> stars;
 void Setup() {
  stars.Size(500);
  for ( int i=0; i<(int)stars.length; i++ ) {
   stars[i].Set((int)((double)this->w*uniform()),(int)((double)this->h*uniform()));
  }
 }

 void Between() {
  if ( input->KeyDown(DX_SPACE)) for (int i = 0; i < (int)stars.length; i++) {
   stars[i].x += (int)(uniform()*3.0 - 1.5);
   stars[i].y += (int)(uniform()*3.0 - 1.5);
  } else if ( input->KeyDown(DX_LEFT) ) for (int i = 0; i < (int)stars.length; i++) {
   stars[i].x -= 1;
  } else if ( input->KeyDown(DX_RIGHT) ) for (int i = 0; i < (int)stars.length; i++) {
   stars[i].x += 1;
  } else if ( input->KeyDown(DX_UP) ) for (int i = 0; i < (int)stars.length; i++) {
   stars[i].y -= 1;
  } else if ( input->KeyDown(DX_DOWN) ) for (int i = 0; i < (int)stars.length; i++) {
   stars[i].y += 1;
  }
 }

 Crayon ink;
 void Render() {
  for ( int i=0; i<(int)stars.length; i++ ) {
   ink.Pick((Colors)(i+5));
   Rectangle(ink,stars[i].x-1,stars[i].y-1,stars[i].x+1,stars[i].y+1);
  }
 }

};

```