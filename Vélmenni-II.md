# Skil á verkefnum
1. Hvert verkefni hefur sitt .md skjal í github t.d verkefni1.md o.s.fr þar á að vera kóði og mynd af vélmenni leysa verkefni og linkur í video.
1. Skila skal slóð í git á Innu fyrir hvert verkefni
1. Þegar gefin er Krækja (linkur) í lesefni þá er ætlast til að þið lesið og kynnið ykkur það vel, ef þið skiljið ekki hafið þá samband við kennara.

# Verkefni1 15%
Markmið þessa verkefnis er að kynna ykkur allan vél og hugbúnað sem notaður er við smíði vex-keppnisvélmennis.
Uppsetning á hugbúnaði setja saman og keyra. Samsetning er stór hluti af verkefninu , vandið vel samsetningu því hæfni og geta vélmennis ræðst af því hve vel tekst til. Ef ykkur líst ekki vel á vélmenni sem þið fáið afhent takið þá hluti sem ekki eru góðir og setjið aftur saman, eða jafnvel byggið upp aftur frá grunni.
1. Búið til repo sem heitir "vélmenni II" gerið það private 10 stig
1. Gerið mig af collabriator "eirben" 10 stig
1. Setjið upp VEXcode Pro V5 - v2.0.4 [Uppsetning á hugbúnaði](https://www.vexrobotics.com/vexcode-pro?q=&locale.name=English) 10 stig
1. Setja saman einstaklings vélmenni "legacy" [Leiðbeiningar](https://content.vexrobotics.com/docs/v5-clawbot-legacy-build-instructions.pdf) 70 stig
1. Setja saman einstaklings vélmenni V5 [Leiðbeiningar](https://content.vexrobotics.com/docs/V5-Clawbot-BuildInstructions-0720.pdf) 70 stig
1. Setja saman keppnisvélmenni sjá leiðbeiningar [Hér](https://content.vexrobotics.com/docs/Lift_BuildInstructions.pdf) og
eða [Hér](https://content.vexrobotics.com/docs/Stack_BuildInstructions.pdf) eftir því hvaða vélmenni þið viljið smíða. 70 stig

# Verkefni2 15%
Markmið þessa verkefnis er að kynna ykkur og æfa í stillingum á hugbúnaði og forritun vélmennis hvort sem er keppnis vélmenni eða einstaklings vélmenni
1. Að búa til nýtt [verkefni](https://kb.vex.com/hc/en-us/articles/360036286671-Creating-a-New-Project-in-VEXcode-Pro-V5)
1. Stillingar, gaumgefa því að drivetrain ræðst af hve breitt, langt vélmenni er og þvermál hjóla, allir param ráðast af þessu, kynnið ykkur þetta þá á ég við allt sem hér er [Config](https://kb.vex.com/hc/en-us/sections/360007306471-Robot-Config) og í File-Open Turtorials
   * Configure visionsensor
   * Device setup-Drivetrain
   * Device Setup-Motors
   * Device Setup-Sensors
   * Getting Started
   * Tuning the Vision Sensor
   * Using Autocomplete
1. Búið til project og stillið vélmennið miðað við 4 mótora [sjá hér:](https://kb.vex.com/hc/en-us/articles/360038182431-Configuring-a-4-Motor-Drivetrain-in-VEXcode-Pro-V5)  Hafið port 1 og 2 fyrir vinstrihlið, 3 og 4 hægrihlið. Hafið GIRO hlutfall 6:1 600 rpm sem er mjög mikill snúningshraðihraði :-) Bætið við mótor fyrir arm veljið port 5 og claw veljið port 6 20 stig
1. Teiknið upp braut á blað og látið vélmennið keyra eftir henni á golfi, hafa minnst 5 90° beygjur og lengd brautar minnst 6m breidd brautar er 10% meira en breidd vélmennis. Hafið allar lengdir á hverjum legg í teikningu forritð í samræmi við það þ.e vélmennið leysir þraut miðað við teikningu ykkar. Látið vélmenni lyfta armi upp 60° og opna og loka kló þegar komið er á brautar enda. Hafið sömu stillingar og í lið 3. 80 stig
* Bjargir: 
Í Vex pro skoðið File Open examples moving forward og File Open examples turning left 90° og right 90°

# Verkefni3 20%
Vision sensor:
Vision sensor er eins og nafnið bendir til skynjar hluti þ.e hæð og breidd þeirra og fjarlægð þeirra er hægt að skynja einnig ef config skrá er rétt notuð. Vision sensor skynjar einnig mismunandi liti sem við nýtum okkur í verkefnum. Visionsensor getur einnig talið fjölda hluta sem hann skynjar hverju sinni.
Kynnið ykkur vision sensor [Sjá hér:](https://kb.vex.com/hc/en-us/articles/360035951911-Using-the-Vision-Utility-with-the-V5-Vision-Sensor)
1. Búið til verkefni sem byggir á þessu: File-Open examples- Optical Sensing í Vex pro.
Sækið Grænan, bláan og rauðan tening úr keppnis kitti sem kennari lætur ykkur fá. 
vélmennið á að prenta á skjá á íslensku það sem það skynjar t.d "**Þetta er blár hlutur**" 30 stig
1. Búið til project sem birtir videofeed frá vélmenni í símann ykkar :-) . Skoðið [þetta](https://kb.vex.com/hc/en-us/articles/360055918272--Connecting-the-V5-Vision-Sensor-to-a-Mobile-Device) 20 stig
1. Búið til nýtt project sem lætur vélmennið elta aðeins bláan,rauðan,gulan eða grænan tening en stoppar þegar vélmennið er innan 20 cm fá tening, hint ath skoðið hvað W(with) og H(Hight) er í config vision þegar teningur er 20 cm frá. 30 stig
1. Búið til projcet sem flokkar teninga eftir lit og setur hvern lit á ákveðin stað þ.e bláan í bláan reit rauðan í rauðan reit o.s.fr
- Skoðið: File-Open Examples - Using the Arm og Using Claw. 30 stig

# Verkefni4 15%
Legacy VEX cortex :-) Gamla og nýja vinna saman búið til project "legacy" þar sem sem við notum gömlu vélmennin með V5 controller
Þessi vélmenni eru með potientoMeter, UltraSonic, lineSensor encoder og bumperSwitch og eða LimitSwitch og giro.  
1. Project Legacy1: Látið vélmennið fara eftir línu og stoppa 20 cm frá tening . Veljið 3 wire tólið til að velja þessa sensora: LineTracktor og RangeFinder. 50 stig
1. Project Legacy2: Látið vélmennið keyra þar til fyrirstaða er 20 cm frá og beygja þá 90° til hægri eða vinstri (random),látið vélmenni bíða eftir ljósi þ.e stoppa ef lítið ljós. Notið 3 wire Light og RangeFinder. 50 stig

# Lokaverkefni 35%
## Keppnin "Tower takeover"
[Krækja í keppninna 2019-2020](https://www.youtube.com/watch?v=82n4Mwhic0A)

Vegna covid 19 þá eru við hér þ.e misst af 2 keppnum en við tökum upp þráðin hér Kynnið ykkur [þetta](https://www.youtube.com/watch?v=_JVQOiw_OUU)
Hér eru reglunar , kynnið ykkur þær vel þ.e nýtið ykkur þær (hakka) til að fá sem flest stig :-) [reglur](https://content.vexrobotics.com/docs/vrc-tower-takeover/GameManual-20190816.pdf)
Það verða einstaklings lið minni vélmenni og hópa lið með stærri vélmenni stigagjöf er samkvæmt keppnisreglum
einkunn:

- stigagjöf keppni: 70 stig
- Stigagjöf hönnun og frágangur: 10 stig
- Stiggjöf forritun: 20 stig

breyting er gerð í samráði við nemendur :-)

