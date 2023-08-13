# This depends on the platforms you wish to cover.

If you are targeting Microsoft platforms like PCs, Edge browser, Xbox game consoles, then you would need to use PlayReady DRM.

If you are thinking about Google platforms like Android, ChromeOS, Chrome, Firefox, and other browsers that are based on Chromium, then your choice is Widevine DRM.

If you are thinking about covering Apple platforms and products like Macs, iOS, Safari browsers, then your only choice is FairPlay DRM.

Below I mention some of the platforms covered by each DRM:
![image](https://github.com/iamtarachand/Drm-faq/assets/52743758/47d9da0e-4f12-4eed-960e-e442f6a6f00e)


It is really important for you to understand what platform supports what DRM because you may end up in a situation when you are trying to playback your FairPlay protected HLS asset on Windows, and you fail.

Different platforms support different Media Formats and different Media Formats support different DRM types.

![image](https://github.com/iamtarachand/Drm-faq/assets/52743758/68e1e65d-a2ca-4d1f-b653-697896cc6d0f)


PlayReady: DASH, CMAF, HSS/MSS
Widevine: DASH, CMAF
FairPlay: HLS, CMAF

Start with identifying platforms you wish to cover. Answering this question will clarify DRMs you need to use. Choosing a media format, player, encoder is just a matter of choosing a product, reading its manual, and understanding what DRM it supports.

![image](https://github.com/iamtarachand/Drm-faq/assets/52743758/de2ad081-b344-46c0-9f59-7a7354eff744)

PlayRady: DASH, CMAF, Smooth Streaming
Widevine: DASH, CMAF
FairPlay: HLS, CMAF