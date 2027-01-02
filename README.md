current statues of this GitHub project - unfinished

# ESP32-CONTROLLED-SERVO-CLOCK
Servo digital clock controlled via an esp32 connected to wifi to get the real life time


-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
TABLE OF CONTENT
- [overview](#overview)
- [finished project - pictures, explanations etc](#finished-project)
- [GUIDE - main part tells you how to build the project yourself](#guide)
- [Notes - lots of my notes, thoughts etc while building this](#notes)
- [Credits/references - where I got some of my ideas from](#credits--references)
- [licence](#licence)
- [AI usage](#ai-usage)
- [upgrades](#upgrades)

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# OVERVIEW :
This is a mechanical digital-style clock that displays time using rotating segments to form numbers, rather than traditional clock hands.

The clock uses individual servo motors to move each segment into position, creating a seven-segment digital display.

The display does not produce its own light, so external lighting is required. It is also quite noisy due to the movement of the servos.


i created this project as a challenge for my self, i also really wanted a cool looking clock to hang up in my room and i saw other do this kind of project on Youtube/tiktok
the main things I wanted to build on were my: PCB skills, 3d modelling and putting my work out there, like here on GitHub.


if you want to create this your self this is the guide (the total cost also may vary and this project is quite expensive but very cool). 



-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------



# FINISHED PROJECT  

I have come super far ever since I had started this project back June on Macondo when hack club was funding that. I have come super far from drawing all my schematic wiring by hand with wires. I have learned so much from how to use electrical rule checker to making friends who are into the same stuff as me (and not even knowing we were in the same class).




-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# GUIDE 

alright so you want to built my crappy little clock your self.

quick note: you don't have to use EXACTLY what I use this is just what I personally used, if you find something cheaper or better please use that this is just how I my self did it, please experiment with different things.

I bought most of my stuff from amazon.


TOTAL COST:
(not including tools)

-----------------------------------------------------------------------------------------------------------------------------------
# tools

-3d Printer, doesn't need to be very big ( I used the Creality Ender-3 V3 SE)

-soldering iron, I used the FNIRSI HS-02A

-drill 

------------------------------------------------------------------------------------------------------------------------------------

# Components
  and stuff

------------------------------------------------------------------------------------------------------------------------------------
### 


**Quantity Needed:**
**LINK** - []()
**Notes:**

------------------------------------------------------------------------------------------------------------------------------------
### ESP32

the brains of the operation (the microcontroller, but any WIFI able ESP should work, e.g. seed studio esp32 c3 [link](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html?srsltid=AY6E962Z_qXFC_s44dhfpcpMxD0mapp11ouMChXeH1UdkA34S8Y6iYx0))

**Quantity Needed:** 1
**LINK** - [ESP32 Development Board](https://www.amazon.co.uk/dp/B0B4DPKJTQ)
**Notes:** I bought a pack of 2 as I needed an extra one for other projects but just about any esp32 like this one should work


------------------------------------------------------------------------------------------------------------------------------------
### SERVOS
motors that will move the segments


**Quantity Needed:** 21-28
**LINK** - [servos I used link 1](https://www.amazon.co.uk/Helicopter-Airplane-Compatible-Projects-Raspberry/dp/B0H8SDQPG5?pd_rd_w=ZmT1P&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=Q4TAVBNY9TQW4YQFSXTF&pd_rd_wg=BXO0u&pd_rd_r=ef14536b-7203-4f5d-b76e-1259ac5a05e0&pd_rd_i=B0H8SDQPG5&psc=1&ref_=pd_basp_d_rpt_ba_s_0_1_i) [2nd servo link](https://www.amazon.co.uk/Helicopter-Airplane-Control-Compatible-Arduino/dp/B0FGJRQC5S?pd_rd_w=ZmT1P&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=Q4TAVBNY9TQW4YQFSXTF&pd_rd_wg=BXO0u&pd_rd_r=ef14536b-7203-4f5d-b76e-1259ac5a05e0&pd_rd_i=B0FGJRQC5S&psc=1&ref_=pd_basp_d_rpt_ba_s_0_2_i  )
**Notes:** I have used both and they seem to work fine and have practically the same horn. quality may vary and they are also quite noisy but due to the amount needed for this project I tried to cut costs as much as I could. better alternative may exist.


------------------------------------------------------------------------------------------------------------------------------------
### 5V Power Supply (10A)

better, cheaper power supply may exist but I wanted this to be closed and safe unlike another power supply I tried where I had to connect bare mains wires (very dangerous 240V) so I went with this as I also have a cat and I didn't want wany accidents happening

**Quantity Needed:** 1
**LINK** - [amazon link](https://www.amazon.co.uk/AC100-240V-Transformers-Wireless-Connector-5-5mmx2-1mm-5V-10A-50W/dp/B07P7FGKN6?pd_rd_w=HyphP&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=6H7QS6ERVYWPSGXQ0P99&pd_rd_wg=b2mVk&pd_rd_r=4a0396e9-2759-4ee9-b6d5-a35ac104a100&pd_rd_i=B07P7FGKN6&ref_=pd_basp_d_rpt_ba_s_0_3_i&th=1 )
**Notes:** i love this power supply, it worked quite well no complaints except that it has a barrel connecter so u will need an adapter (barrel adapter pack- I bought and used these)[https://www.amazon.co.uk/HANZMQIYJJ-Connector-Terminal-Suitable-Security/dp/B0GGHCNSW7?pd_rd_w=3VT8v&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=0QFZW6HYTMXVZ055RR77&pd_rd_wg=cUBKi&pd_rd_r=ccb2d626-c053-4f3a-aa24-65777b2916d8&pd_rd_i=B0GGHCNSW7&psc=1&ref_=pd_basp_d_rpt_ba_s_0_2_i ] of course you could strip the cable and not need a connector but i liked how easily and adapter was to disconnect and I haven't tried stripping it and using the bare wire as it may be dangerous.


------------------------------------------------------------------------------------------------------------------------------------
### Wooden Board

I bought this cut to the size where I wanted it to fit on my wall and I intended to cut it after I had placed all the servos and stuff so the size I use may not fit your wall, please check before buying.

**Quantity Needed:** 1 
**LINK** - [MY CUT website with my measuremnts](https://www.cutmy.co.uk/wood/mdf-board/standard/3mm/L100-W50/ )
**Notes:** I didn't buy primer or rounded corner but they may have made the spray paint stick better and the corners look nicer and less dangerous, if you do get them please message me if they are worth the money. oh also you can use like anything u want just need to be able to stick the servos on eg: ply wood (experiment Ur self this whole project is more of a guide or blueprint for others to use)


------------------------------------------------------------------------------------------------------------------------------------
### Spray paint

I wanted my background white and the segments a different colour so they would stand out, this is not necessary purely an aesthetical choice

**Quantity Needed:** 1 or 2
**LINK** - [spray paint can (black) bought on amazon](https://www.amazon.co.uk/Quick-Colour-Black-Satin-Spray/dp/B0DQ5X5J47?pd_rd_w=IT6q0&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=1RF658MYAMMREWQJY3HB&pd_rd_wg=SnNvU&pd_rd_r=1b2500d5-9960-4874-b2db-0d5a4c66d611&pd_rd_i=B0DQ5X5J47&ref_=pd_basp_d_rpt_ba_s_0_2_i&th=1 )
**Notes:** please feel free to experiment different colours and stuff. also primer on your wooden board MAY make the spray stick better however I haven't tested that. also for the texture I wanted I used the lid to make little scratches and dents etc just for aesthetics. also paint the board outside in with newspaper on the ground, read the can and follow the instructions, I did 2 coats of this and I liked the result.


------------------------------------------------------------------------------------------------------------------------------------
 ### Hot Glue and blue tac
 
 used to attach servo horn to segment and servo to board, use may vary.

**Quantity Needed:** depends on use but quite a bit of both, I used like a half a pack of blue tac and too many glue sticks to count, but you may need more  glue sticks: like 5  blue tac: 1-2 packs
**LINK** - [blue tac link from amazon](https://www.amazon.co.uk/dp/B08TTHRXMV?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1) saddly i have no link for the glue sticks and glue gun as i had them laying around my house (sorry....)
**Notes:** they both have strength and weaknesses but I used the blue tack for the segment to horn attachment and the hot glue for servo to board. the hot glue holds really well but is hard to remove and the blue tac is easy to manipulate and change even after sticking but it doesn't hold as well, not recommended for servo to board attachment.



-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# NOTES

I had many troubles through my progress and this is pretty much how I fixed them. mind you this was probably like my 2nd ever project. I don't think I will be continuing this project as I have been doing it on and off for a few months due to school (Year 11) so I have been focused on my GCSE's, however i may come back to it one day as there are a couple things I could fix, which I will be putting in the upgrades section.


 
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Credits & References 

THESE ARE CREDITS NOT MY OWN ASSETS, THEY DO NOT FALL UNDER MY LICENCE AND THEY HAVE THEIR OWN, I HAVE TAKEN INSPIRATION FROM THEM.  [MY LICENCE](#licence)

- soldering iron ----   [offical webiste](https://www.fnirsi.com/products/hs-02-3d?srsltid=AY6E962jd7if-d-jk5SytVi9OKL2Q2wEuzVKhsm1utMspNvsCKmwmGF3)
  FNIRSI  I loveee this thing its so good and I will be using it for a lonng time.
  
- @Wave_422755  --- [print file i used](https://www.printables.com/model/659275-sg90-servo-horn)
  this thing saved me when I lost a horn and I was able to use this model to print another one. though I did have to print a special segment just for it, it worked amazingly and it saved me.   
  
- amazon ---   [amazon link(its the .com)](https://www.amazon.com)
  I had bought so much of my stuff from here, prime saved me so much time and the fast delivery was amazing.

  
- @MichaelKlements --- [video](https://www.youtube.com/watch?v=SKNxyh06X1c)
  took quite a bit of inspiration from this video, yes he uses the same pca9685 chip but i had started this project using that long before i saw the video, i more of copied the segment shape as it liked it and saw it worked quite well.  

  
- ADAFRUIT --- [servo driver github](https://github.com/adafruit/Adafruit-16-Channel-PWM-Servo-Driver-PCB/tree/master)
  took lots of inspiration for my own PCB and I learned a lot from the schematic, I copied the reverse voltage protection for another servo driver PCB I am working on.   

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# LICENCE

All original designs, files and assets created by me
for this project may be freely used, modified and
redistributed.

No permission or credit is required.

Third-party materials are excluded and remain subject
to their respective licences.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# AI USAGE
I know this is like a big online topic and I don't really know how to feel about it however, I have used AI during lots of my project for help and assistance. examples help with this GitHub paraph structure (i did not copy paste anything without know what it means) i have used AI to help me plan my steps and help plan what to buy, i used AI to assist me in learning how to make PCB's

I do feel it is wrong to copy paste AI responses without know what they mean and feels it is quite a bit like cheating, I think AI should help us accelerate learning not do everything for us. 

I did use AI to code everything as I am not a coder, I don't have the time to learn to code and I attempted to understand how it worked I really did but with school and everything its been quite difficult, as well as home life, this isn't an excuse and I genuinely wish I had the time to learn, after I leave school I really do hope I will try and learn how to code without AI but for now I did use AI in my code and I did copy paste it.


------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# UPGRADES 

-











