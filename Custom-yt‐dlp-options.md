## Using custom yt-dlp options
ytDownloader uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) (a command-line tool) to download video and audio files. When you click on '**Download**', ytDownloader starts `yt-dlp` with the necessary options. For example, the program adds the option `--embed-thumbnail` to embed thumbnails.
Here is an example command:
```bash
yt-dlp --extract-audio --audio-format mp3 https://youtu.be/aqz-KE-bpKQ
```
The following command downloads an mp3 file from the video.

`yt-dlp` supports lots of options. The supported options are listed [here](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#general-options).

You can add your custom options, which will be used when downloading files. They will override the options set by the program.

<img width="710" height="200" alt="image" src="https://github.com/user-attachments/assets/7ce3638f-9df2-4b8e-a11a-aaecbd2b0f16" />