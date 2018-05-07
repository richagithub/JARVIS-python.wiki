Use youtube-dl (it WORKS !!)     
[https://stackoverflow.com/questions/41931230/how-to-download-udemy-videos](https://stackoverflow.com/questions/41931230/how-to-download-udemy-videos)   

Video:   
[https://www.youtube.com/watch?v=XVuzSfVpFfE](https://www.youtube.com/watch?v=XVuzSfVpFfE)   

Run powershell as administration   
```
pip install youtube-dl
youtube-dl --help
```   

Goto directory where you have to save:
```
youtube-dl -u user@gmail.com -p password course https://www.udemy.com/the-complete-angular-master-class/learn/v4/
```   

OR use index numbers to download all videos: [https://askubuntu.com/questions/694848/how-to-download-a-youtube-playlist-with-numbered-prefix-via-youtube-dl](https://askubuntu.com/questions/694848/how-to-download-a-youtube-playlist-with-numbered-prefix-via-youtube-dl)   
```
D:\UDEMY_NG>youtube-dl -u multipremp@gmail.com -p Ayranika@2017 -o "%(playlist_i
ndex)s-%(title)s.%(ext)s"  https://www.udemy.com/the-complete-angular-master-cla
ss/learn/v4/
```
