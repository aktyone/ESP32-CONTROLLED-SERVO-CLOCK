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

i have come super far and i had started this project back june on maconda when hack club was funding that. i have come super far from drawing all my schematic wiring by hand with wires. i have learned so much from how to use electrical rule checker to making friends who are into the same stuff as me (and not even knowing we were in the same class).




-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# GUIDE 

alright so you want to built my crappy little clock your self.

quick note: you dont have to use EXACTLY what i use this is just what I personally used, if you find something cheaper or better please use that this is just how I my self did it, please experiment with different things.

I bought most of my stuff from amazon.

-----------------------------------------------------------------------------------------------------------------------------------
# tools
3d Printer, doesn't need to be very big ( i used the Creality Ender-3 V3 SE 
------------------------------------------------------------------------------------------------------------------------------------
# Components
  and stuff

-ESP32
the brains of the operation (the microcontroller, but just about any thing should work that connects to wifi, eg: seed studio esp32 c3)

- Quantity Needed: 1
- LINK - [ESP32 Development Board](https://www.amazon.co.uk/dp/B0B4DPKJTQ)
- Notes: I bought a pack of 2 as I needed an extra one for other projects but just about any esp32 like this one should work

  
~Servos --- I have used both and they seem to work fine - 
LINK 1 : https://www.amazon.co.uk/Helicopter-Airplane-Compatible-Projects-Raspberry/dp/B0H8SDQPG5?pd_rd_w=ZmT1P&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=Q4TAVBNY9TQW4YQFSXTF&pd_rd_wg=BXO0u&pd_rd_r=ef14536b-7203-4f5d-b76e-1259ac5a05e0&pd_rd_i=B0H8SDQPG5&psc=1&ref_=pd_basp_d_rpt_ba_s_0_1_i   
LINK 2 : https://www.amazon.co.uk/Helicopter-Airplane-Control-Compatible-Arduino/dp/B0FGJRQC5S?pd_rd_w=ZmT1P&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=Q4TAVBNY9TQW4YQFSXTF&pd_rd_wg=BXO0u&pd_rd_r=ef14536b-7203-4f5d-b76e-1259ac5a05e0&pd_rd_i=B0FGJRQC5S&psc=1&ref_=pd_basp_d_rpt_ba_s_0_2_i    

~5V Power Supply --- I have used this one however i think just about any good 5v power supply should work (DONT using anything over 10A as this one is 10A and I haven't test anything above this and it may be dangerous idrk) -  
LINK : https://www.amazon.co.uk/AC100-240V-Transformers-Wireless-Connector-5-5mmx2-1mm-5V-10A-50W/dp/B07P7FGKN6?pd_rd_w=HyphP&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=6H7QS6ERVYWPSGXQ0P99&pd_rd_wg=b2mVk&pd_rd_r=4a0396e9-2759-4ee9-b6d5-a35ac104a100&pd_rd_i=B07P7FGKN6&ref_=pd_basp_d_rpt_ba_s_0_3_i&th=1 

~Barrel Adapter for 5V Power Supply --- I have used this one - 
LINK : https://www.amazon.co.uk/HANZMQIYJJ-Connector-Terminal-Suitable-Security/dp/B0GGHCNSW7?pd_rd_w=3VT8v&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=0QFZW6HYTMXVZ055RR77&pd_rd_wg=cUBKi&pd_rd_r=ccb2d626-c053-4f3a-aa24-65777b2916d8&pd_rd_i=B0GGHCNSW7&psc=1&ref_=pd_basp_d_rpt_ba_s_0_2_i 

~Wooden Board --- i used the company my cut and i ordered an MDF board with a thickness of 3mm and size of 400mm by 750mm, I didn't buy any primer rounded corners or anything (as its quite expensive) but they may help. really any board should work like plywood etc this is just what I used please feel free to experiment - 
LINK : https://www.cutmy.co.uk/wood/mdf-board/standard/3mm/L100-W50/ 

~ Spray Paint for Wooden Board --- only buy this is if u want a black board background like mine, other paints may work better and background designs, this is just how I made mine PLEASE feel free to experiment yourself - LINK : https://www.amazon.co.uk/Quick-Colour-Black-Satin-Spray/dp/B0DQ5X5J47?pd_rd_w=IT6q0&content-id=amzn1.sym.2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_p=2da928d6-f2b9-47b7-8022-e0d23c04cce8&pf_rd_r=1RF658MYAMMREWQJY3HB&pd_rd_wg=SnNvU&pd_rd_r=1b2500d5-9960-4874-b2db-0d5a4c66d611&pd_rd_i=B0DQ5X5J47&ref_=pd_basp_d_rpt_ba_s_0_2_i&th=1 

~ Hot Glue OR Blue tac --- they each have their own ups and downs -blue tac doesn't hold as well but can be easier move while hot glue holds better but is harder to move after is sets. they are needed to hold the segment and the servo together. I have tried both and I ending up going with blue tac as my hot glue worked too well and I couldn't move the segment to readjust it. both should work. for glue I don't have a link as I just used the hot glue gun and glue sticks I had laying around in my house however just abtout any hot glue should do. 
 BLUE TAC LINK : https://www.amazon.co.uk/dp/B08TTHRXMV?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# NOTES

I had many troubles through my progress and this is pretty much how i fixed them. mind you this was probably like my 2nd ever project

-anyone can freely use all MY assets, no need for mentions or credits.
I don't think I will be continuing this project as I have been doing it on and off for a few months due to school (Year 11) so I have been focused on my GCSE's, however i may come back to it one day as there are a couple things i could fix, which i will be putting in the upgrades section.


 
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Credits & References 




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











