Welcome to the NY_Laser_project_v2.0 wiki!

c++でOpenCVの導入方法  
https://qiita.com/koteko/items/60936f34f21d7decf0b5#comments  

参考サイト  
https://lazey.adamcatley.com/  

通信仕様
```
packet[0] = p.brightness;  
packet[1] = p.resereved;  
packet[2] = p.x & 0xFF;  
packet[3] = p.x >> 8;  
packet[4] = p.y & 0xFF;  
packet[5] = p.y >> 8;  
```