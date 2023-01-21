# Frequently Asked Questions
## Recommended smartphone mounts
- Use alone (waidayo mode)
    - We recommend a stand with a slit so that you can charge at the same time.
    - https://www.amazon.co.jp/dp/B07YZ9F1WV/ref=cm_sw_r_tw_dp_U_x_.ujXEb7EH5BG9
    - Qi compatible stand looks good

- Use in conjunction with Bamokya (Face2VMC mode)
    - The one that fixes the iPhone to the neck (neck holder)
    - https://www.amazon.co.jp/dp/B07MLQ7XSR/ref=cm_sw_r_tw_dp_U_x_7ItWEbXKR67ZR
    - The one who holds the VIVE tracker on his head
    - https://www.amazon.co.jp/dp/B01LVYRCFN/?coliid=I365R86X5YVAM4

## troubleshooting
- Eyes vibrate, etc. do not move well, do not stop
    - Eye Tracking is ON, Eye Traking Offset set to 0
    - https://twitter.com/nmch1222/status/1262977166657990659
- My hair is green, but I want you to be able to change the background color of waidayo for PC.
    - **[Oredayo4V (Win)](https://sabowl.booth.pm/items/2109251)** and **[Oredayo4M (Mac, Linux)](https://github.com/gpsnmeajp/Oredayo4M) You can change the background color etc.**
    - **[EVMC4U](https://booth.pm/ja/items/1801535)** can also be used to create your own distribution environment using Unity.
- I tried to use EVMC4U, but the model did not come out.
    - The automatic loading function of the EVMC4U model is not supported.
    - Please watch the old tutorial video instead of the latest tutorial video of EVMC4U.
    - https://www.youtube.com/watch?v=L5dkdnk5c9A
- PUKUU (Blendshape) does not work
    - If you are using an older Face ID-enabled device such as iPhone X, it may not work.

## When the model does not work on the PC
<img src="https://github.com/gpsnmeajp/waidayo/blob/readme_img/img/localnetwork.jpeg?raw=true" width=25%/>

Regardless of the software you want to use, follow the steps below to ensure that waidayo for PC works properly. Then try the software you want to use. 

+ Execute the following with administrator privileges to create a firewall permission rule. (12351: mocopi, 39500: EDDP for Unity, 39539,39540: VMCProtocol)  
 `netsh advfirewall firewall add rule name="waidayo" dir=in action=allow protocol=udp localport=12351,39500,39539,39540 profile=private,public localip=any
`
+ (iOS14 or later) Make sure that "Local Network" is turned on in the settings.
+ Make sure your iPhone is connected to Wi-Fi
+ If your iPhone's VPN connection is on, turn it off
+ If you are using an iPhone antivirus app (especially one with VPN or internet fraud protection), please turn it off.
+ If you are using the ad blocking app on your iPhone, please turn it off.
+ Turn off your iPhone and then turn it on again.
+ Turn off your computer and then turn it on again.
+ If software other than waidayo for PC is running, please stop it.
+ Make sure the model is loaded with waidayo for PC. (There is only a greenback, not loaded if there is no model)
+ Make sure your PC and iPhone are connected to the same network (make sure they are connected to the same router)
+ If your PC has security software, try turning it off.
+ Try set "Private" the Windows Network Profile.
+ Try turning off the Windows firewall.
+ If you have multiple network devices on your PC, please disable the extra ones.
+ Finally, turn your iPhone off and then back on again.
+ Finally, turn your computer off and then back on again.
+ If it still does not connect, the router settings (privacy separator) etc. may be working. please confirm.
+ If it still doesn't connect, your PC may be in some abnormal state. please confirm.
+ If you still can't connect, There is no means. 

## Note
- Multiple apps (waidayo for PC, Bamokya, Oredayo4V / M, VSeeface, etc.) that use the same receiving port on the PC cannot be used at the same time.
- waidayo for PC is loaded if it is T pose. Not loaded for greenback only. Place the VRM file in the correct location.
- (For technicians: Pay particular attention to Virtual Box's virtual NIC. If you prioritize the waidayo network metrics, you don't have to disable it.)


## [◀ Back](https://github.com/nmchan/waidayo/wiki/) 