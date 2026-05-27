# HOW TO GET A BOSE SOUNDTOUCH TO PLAY THE RADIO

## Important Shout Out

**_I did not write any of this tool!_**

The tool is called [SoundPloyV1](https://gist.github.com/gmuth/3cb7945df6654a965a8a4c60de2627b5) and is created and maintained by [gmuth](https://gist.github.com/gmuth). Check out the [original instructions here](https://gist.github.com/gmuth/3cb7945df6654a965a8a4c60de2627b5) in case I missed anything.

I was looking for an age for a **no additional server** solution as I feel its pretty naff of Bose to just turn everything off without providing an alternative. This is a fantastic lightweight and simple solution for radio lovers so a huge thank you to Gmuth! 🙌

## My Setup

I am on an M3 mac running MacOS 26.4.1 using zsh (the default terminal). Things are likely to be different for other platforms. I have a Bose SoundTouch 10 and its working a dream.

## Prerequisites

1. Buy a Micro USB to Female USB Adapter ([I bought this one for £3](https://www.amazon.co.uk/dp/B00FRI2TOK?ref=ppx_yo2ov_dt_b_fed_asin_title))
1. Format a USB stick to FAT32

## 1. Get SSH access

1. Get the IP Address of your SoundTouch speaker
   1. Go on the official Bose SoundTouch App
   1. Go to Settings
   1. Go to About
   1. Go to Speaker Details
   1. Make a note of the IP Address
1. Optional - Modify the .json files, these contain the streaming URLs that will be assigned to your Speaker Presets. (Make sure to use `http://` not `https://` for the `streamUrl`.)
   The current selection is just my personal choice:
   1. Do!!You!!!: https://doyouworld.out.airtime.pro/doyouworld_a
   1. Voices: https://voicesradio.out.airtime.pro/voicesradio_a
   1. Worldwide FM: https://worldwidefm.out.airtime.pro/worldwidefm_b
   1. Loose FM: https://loosefm.radiocult.fm/stream
   1. NTS 1: https://streams.radiomast.io/nts1
   1. NTS 2: https://streams.radiomast.io/nts2
1. Copy all of the contents of the PUT_ME_ON_A_USB to the root of the USB (not within a folder).
1. Plug the USB into the Service port on the back of your speaker
1. Open a terminal and type `ssh -oHostKeyAlgorithms=+ssh-rsa root@<YOUR_BOSE_IP_ADDRESS>` e.g. `ssh -oHostKeyAlgorithms=+ssh-rsa root@192.168.1.234`

   You should see something like

   ```
   Device name: "Radio Reggie's SoundTouch 10"
   Country GB, Region GB
   root@rhino:~#
   ```

   at this point you're controlling the speaker

1. Recommended - Make sure you can ssh back onto the speaker without needing the usb again by typing `touch /mnt/nv/remote_services`

### Extra Links

- [Original Discovery/Discussion](https://hackaday.com/2014/09/30/finding-a-shell-in-a-bose-soundtouch)
- [First Hack Discovery](https://flarn2006.blogspot.com/2014/09/hacking-bose-soundtouch-and-its-linux.html)

## 2. Set the Playlists

1. SSH back onto the speaker if not already (you should see a # in the terminal)
1. Keep the USB stick in and run `curl -s soundploy.gmuth.de/v1/install | sh && reboot`
1. Thats it 🤞
