============================================================
🚀 Menjalankan Server
============================================================

Step 1: Jalankan Server:
```
python Server.py 5000 (if error you use port 5555 or other)
```
Output yang diharapkan:
```
(Server listening on port 5000...)


Step 2: Jalankan Client:
```
python ClientLauncher.py localhost 5000 25000 movie.Mjpeg
```

Parameter:
- `localhost` = server address
- `5000` = RTSP port (harus sama dengan server)
- `25000` = RTP port untuk terima video (bisa port lain > 1024)
- `movie.Mjpeg` = nama file video

### **Step 3: Gunakan GUI**
Window GUI akan muncul dengan 4 tombol:

1. **Klik "Setup"** 
   - Establish koneksi dengan server
   - Status: INIT → READY
   - Terminal server: "processing SETUP"

2. **Klik "Play"**
   - Mulai streaming video
   - Status: READY → PLAYING
   - Video akan muncul di window
   - Terminal client: "Current Seq Num: 1, 2, 3..."
   - Terminal server: "processing PLAY"

3. **Klik "Pause"**
   - Pause video
   - Status: PLAYING → READY
   - Terminal server: "processing PAUSE"

4. **Klik "Play" lagi**
   - Resume video dari frame terakhir

5. **Klik "Teardown"**
   - Stop dan close semua
   - Window GUI akan tertutup
   - Terminal server: "processing TEARDOWN"

---# video-streaming-program
