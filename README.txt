AutoClipper - Offline Streamer Auto-Clipper
=========================================

Welcome to AutoClipper! This tool automatically detects audio spikes or custom wake words while you stream, saves the OBS replay buffer, transcribes the audio, tracks your face, and generates a vertical TikTok/Shorts ready clip—all 100% offline.

Setup Instructions:
-------------------
1. Open OBS Studio.
2. Go to Tools -> WebSocket Server Settings.
3. Check "Enable WebSocket server".
4. Set the Server Port to 4455 (default).
5. Click "Show Connect Info" and copy the Server Password.
6. Open AutoClipper, paste the password in the OBS Settings section, and click "Start Listening".

Requirements:
-------------
- OBS Studio with Replay Buffer enabled.
- For AI Transcription to use your GPU, you must have an NVIDIA GPU and install the CUDA Toolkit. 
  Otherwise, transcription will fall back to CPU mode (which is slower but still works!).

Enjoy!
