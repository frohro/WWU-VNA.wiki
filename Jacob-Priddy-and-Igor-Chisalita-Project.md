# Abstract
Vector Network Analyzers are used to test component specifications and verify design simulations to make sure systems and their components work properly together. These devices are very useful during while designing circuits that have various components that must interact with each other. However, vector network analyzers are very expensive; in the thousands of dollars range. Dr. Frohne wanted to design and build a vector network analyzer that would provide accurate results while being affordable. For the past few years, he has been trying to improve his VNA design by assigning the VNA as a class project. Picking up from the progress made by previous classes, the goal has to been to reduce the noise during high frequency testing that is causing poor performance. The main attempts at a solution are a combination of hardware and software improvements.

# Project Definition
This project has been in development for a few years now; being worked on by Dr. Frohne's "ENGR 357" classes each spring quarter. The project goal was to design, improve, and calibrate a "Vector Network Analyzer", VNA, device. The previous classes from years before had come far with their designs with each year improving the previous. Now, picking up where the previous year left off, testing needs to be done to determine how the VNA can be improved to be an accurate and reliable device as its purpose is a precision measurement tool.

# General
Our group much like the other groups had some troubles getting the original revision board going. Digging into the boards behavior, we found initially (with the help of Dr. Frohne) that one of the capacitors was wrong (C12 on the original 0.4 revision schematic from .01uF to 1nF). Once that capacitor value was fixed on the schematic we had to replace it on the physical board. Once we did that we started getting more coherent results. Although the numbers coming from the board were not very repeatable. This is a big problem, if the numbers are not repeatable, we cannot expect accurate results. The standard deviations were also terrible for the harmonic frequencies. Not even one significant digit of constant standard deviation. This of course was unacceptable. We originally thought the cause of this issue was from higher frequency interference, that introduced aliasing when we did our conversion at a sample rate of 500 Hz. To address these issues, we implemented several hardware and software changes discussed below.

# Hardware Improvements
While testing it was also noted that repeatability would improve if you were disconnected from a switching power supply. For example when taking measurements on my laptop when it was plugged in, the results would be less repeatable than if it was running from the battery. This probably the DC offset coming into the measured channel needs to be beefed up to be come more resistant to interference.

## Original On Board Change
We first thought we could improve the LPF on the old PCB by replacing all of the 5.1 k Ohm resistors with 51k Ohm resistors. This slightly improved repeatability, but at the cost of about 9dB of gain. This was not ideal so, on our second revision, we set out to redesign a better low pass filter with a much quicker drop off rate to quell those early 4kHz and above frequencies that could potentially be causing aliasing when we were sampling at 8kHz. Therefore we proceeded with a new design for a LPF.

## Low Pass Filter Design
An new addition to the low pass filter was that we added an inductor. It was added in series in order to knock out some of the higher harmonics. If the inductor and capacitor of the LPF are picked properly, you can set the resonant frequency of the LC circuit in the LPF to help out harmonics of the intermediate frequency to be able to get a better range of measurements on the measured device. Since the input wave was a square wave the higher harmonics could be used for measurements instead of sending out a first harmonic at that frequency, so the goal of the LPF was to not cut off those frequencies too much.



The new LPF cutoff frequency is about 1.1kHz and it steeply descends to gain of around - 140 dB. In comparison to the old LPF when we would see not as a steep descend, and it would only drop to about - 65 dB for the same frequency range of 100Hz to 100kHz. Also, the gain of the old LPF would start off at -9 dB. With new improvements we got it to start at 0 dB.

## Board Component Placement
We tried to move all the components to the top side of the board. Placing all the components on the top side helped us reduce the interference from the clock on the micro controller by creating an isolation layer on the bottom.  We weren't able to place all of them, so we have few components on the bottom side, however they don’t interfere much, because they are used for digital communication which is much more forgiving when it comes to interference. It also should not interfere with measurements because they are on the I2C circuit. This unfortunately did not seem to help much. It may have been an improvement that we were not ready for yet, that could have been beneficial in the future one other noise is reduced.

## Intermediate Frequency Value
While working on the project, an interesting quirk came to our attention. The standard deviation (repeatability) of the results (at least of the transfer functions) seemed to be related to the intermediate frequency used. Our group then conduced some tests to graph the standard deviation of the first harmonic vs the F_IF for both our new and our old board. Refer to the bottom of this page for the actual value results, although it seemed that the optimal intermediate frequency varied for board, but spiked up after 1kHz. One reason for the variance is that the intermediate frequency lines up with the harmonics

# Software Improvements
The base code that Dr. Frohne had provided had a default sample rate of 8kHz. This is not high enough, as any passive low pass filters that we tried designing that let the first harmonic of the intermediate frequency of about 500Hz were able to have a high enough attenuation for frequencies at 4kHz and above. The best we were able to come up with was about -15 dB to -20 dB at 4 kHz. The filter we designed had a drop of about -15 dB at 4 kHz, which is the cutoff for what we can let through when sampling at 8kHz. So the sample rate needed to be brought up. The base code was able to get sample rates of upwards of 25kHz. This now brought the cutoff on our new low pass filter to 12.5kHz, which corresponded to a gain of -95 dB (according to LT spice simulation). This is much better for the implementation as those higher harmonics that can introduce aliasing are now so quiet. There are still plenty of benefits from sampling even faster which led us to implementing DMA.

## Python Code
A python script was written to ease the data collection. Also, the script would test the repeatability results for the VNA. As as result, we would receive data for the Mean, Standard Deviation and Variance for the magnitude and phase of the first four harmonics (the first, third, fifth, and seventh).

## Direct Memory Access (DMA)
Some of the benefits to sampling faster include reducing quantization noise, because of the wider range of frequencies. DMA was implemented with a ping pong buffer on 2 channels, one for the reference pin, and one for the measured pin. The DMA fills up one buffer, and then swaps it out for the other one continuing on so that you do not need to stop while sampling. Although something seems to be wrong with this implementation as the first iteration at lower frequencies the first buffer swap (at higher frequencies this happens on more than one buffer swap) seems to cause a jump in the sampling, implying that it is not swapping out the buffers fast enough.



Python script output for all data points taken on the STDEV vs W_IF graphs for the new board:


***
`
Frequency = 10000000
Samples = 20
Port = COM5
FS = 7956
N = 1920
F_IF = 255
T = 0.00012569130216189038


Measurement 1
Ref: (996960.8260648481-418905.7511779795j)
Meas: (938880.1074765008-279311.7955465759j)
H1: (0.9004791974448445+0.09820257378180323j)
H3: (1.257404399811696-0.3883223026956463j)
H5: (2.6471011185059314+0.02487580457075692j)
H7: (-1.313634129996931-0.39804701070070153j)


Measurement 2
Ref: (-579992.2444043537-896260.8011763014j)
Meas: (-429742.01354194497-858064.233380039j)
H1: (0.893497605835047+0.09872089476647301j)
H3: (1.2497371021471213-0.8412852374604551j)
H5: (-0.2240623485411747+0.704594144263135j)
H7: (-0.24198922104919796+0.09767683335048281j)


Measurement 3
Ref: (-717553.9598793648+809827.0252847247j)
Meas: (-728999.6388872247+652031.6151781835j)
H1: (0.8978613323863445+0.10463430061629352j)
H3: (1.3018903943686018-0.3786943026512782j)
H5: (0.4026191678416056+0.18884531255161988j)
H7: (0.4671635572855374+0.25741008597648196j)


Measurement 4
Ref: (785248.7850050749+708405.1839667605j)
Meas: (640996.6753643274+712425.4484538292j)
H1: (0.9012691973346427+0.09418884603804761j)
H3: (1.3715441380385276-0.5564058570281488j)
H5: (0.4404697413116504+1.014719899526324j)
H7: (0.0804715205921384+0.5660480569319609j)


Measurement 5
Ref: (801523.2003385178-723306.442438163j)
Meas: (793284.0443266816-573813.7208576985j)
H1: (0.9015684827132011+0.09768472198295883j)
H3: (1.2017229365976931-0.40564780967062425j)
H5: (0.11929222762679835-0.03373497487567399j)
H7: (0.37916869249313434+0.2892950411556794j)


Measurement 6
Ref: (-747514.1512580706-755171.9289463188j)
Meas: (-597168.6715413762-751837.0418826437j)
H1: (0.898230759854938+0.09835049436902377j)
H3: (1.3131606742306332-1.047255659916163j)
H5: (0.3781075824339246+0.5630960882076095j)
H7: (0.10515549579936154+0.13553796503316298j)


Measurement 7
Ref: (-580018.9036621423+918474.4732757347j)
Meas: (-616685.9168736829+764186.7200720364j)
H1: (0.8979321714908258+0.10437773285162014j)
H3: (1.3152556307652337-0.4042518593977969j)
H5: (0.6669712865556218+0.38294864123496536j)
H7: (1.065396039310268+0.4950336650586404j)


Measurement 8
Ref: (932120.4873099255+502852.84935360786j)
Meas: (792889.5199923329+541259.1220976894j)
H1: (0.901518776061131+0.09433097760068543j)
H3: (1.4468472981865363-0.6001616124775926j)
H5: (0.3224407701863218+1.1128222659661857j)
H7: (-0.3838812147668838+0.41563660509181916j)


Measurement 9
Ref: (446302.89967414545-987305.9217499068j)
Meas: (499707.75548983325-840840.7648166912j)
H1: (0.8971249014033025+0.10059527491501846j)
H3: (1.1181433880940843-0.5758146196124077j)
H5: (0.8099753527177039+0.5383949739205557j)
H7: (0.012344104014208823+0.8952369334123504j)


Measurement 10
Ref: (-1074002.6148514235+26076.499136009596j)
Meas: (-962912.3489203642-86455.55403187918j)
H1: (0.8940827020868063+0.10220654896222241j)
H3: (1.6222198656312121-0.5103264203707502j)
H5: (0.7845223650281071+0.6427056500105663j)
H7: (0.26670188821595925+0.3454152464802286j)


Measurement 11
Ref: (249608.7945352808+1042753.803916214j)
Meas: (117462.27560164675+959558.880527528j)
H1: (0.8958484818347467+0.10179716788059298j)
H3: (1.1957763817517866-0.580864056145539j)
H5: (-3.297860914857025-0.9724439026313793j)
H7: (0.29207195284453913+0.7322809146747736j)


Measurement 12
Ref: (968843.5026992287-479189.76094835316j)
Meas: (918652.5330814719-335108.0111637013j)
H1: (0.8992795925040111+0.0988989052690939j)
H3: (1.2208045149389004-0.3585266254277665j)
H5: (2.293572972245784-2.1069116684182436j)
H7: (-0.12438308329552783-0.42830542439278735j)


Measurement 13
Ref: (-841229.7842876951-665455.9100457851j)
Meas: (-682423.2751473845-676115.5863484226j)
H1: (0.8900483982707451+0.09964889624462214j)
H3: (1.4553200850562158-0.9612868212169181j)
H5: (0.4726935920494602+0.5347068063153669j)
H7: (0.29117439460264616+0.4422519768727768j)


Measurement 14
Ref: (-474500.68845294457+976470.541404593j)
Meas: (-528179.4395721046+821408.8071375465j)
H1: (0.8931463291897443+0.1068960988133909j)
H3: (1.3767784972296204-0.6582641018378808j)
H5: (0.6811611438254708+0.6846712044867896j)
H7: (0.36441238509364754+0.30406520068841414j)


Measurement 15
Ref: (1072167.4539031102+14813.344936346775j)
Meas: (961622.2493131588+116325.93749951033j)
H1: (0.8982231277456156+0.09608596875737659j)
H3: (1.513329505912223-0.4096313227688391j)
H5: (0.6160579212289219+0.6741998441262584j)
H7: (0.420062091927403+0.14762639819570456j)


Measurement 16
Ref: (-234458.34902536392-1050735.1194506427j)
Meas: (-103742.08072518086-959735.8518716799j)
H1: (0.8910595239915801+0.10009588735189519j)
H3: (1.196615461450417-0.751670673303399j)
H5: (-3.9160648932138162-2.2238776462731913j)
H7: (0.22094747147924246+0.9251001406905865j)


Measurement 17
Ref: (-1005905.6712540175+372952.33923347323j)
Meas: (-944080.4883582005+233617.17139984848j)
H1: (0.9008152363020223+0.10174311679598846j)
H3: (1.5889775901978629-0.3116571431792776j)
H5: (3.2882349875963848+1.051698597299882j)
H7: (-1.3485490624450953+1.07463617675235j)


Measurement 18
Ref: (580429.4100125395+893684.1016875006j)
Meas: (432966.2041907122+857002.1426714584j)
H1: (0.8957579809327585+0.09730291949013502j)
H3: (1.2861310360120877-0.6347088950237313j)
H5: (0.3042053855157549+0.39277682023955585j)
H7: (-0.14416178390515394-0.04922965173457145j)


Measurement 19
Ref: (724145.4032937766-811326.3013137745j)
Meas: (731579.3796790446-654799.9755327296j)
H1: (0.8971699244259753+0.10094323677160838j)
H3: (1.1558097406992984-0.5062410754389428j)
H5: (0.37818114684184045+0.32974333903720066j)
H7: (0.29512736400370254+0.29948660598504034j)


Measurement 20
Ref: (-913781.7368997339-553103.0351929534j)
Meas: (-764239.2610351155-585896.9460158272j)
H1: (0.8961270127759361+0.09876141280438484j)
H3: (1.474414548832504-1.0602958542707415j)
H5: (0.4989145172355464+0.7862606644358523j)
H7: (0.6046764383384206+0.9052984003640699j)


H1 Magnitude Mean: 0.9025897202038136
H3 Magnitude Mean: 1.47456589594114
H5 Magnitude Mean: 1.434255826183851
H7 Magnitude Mean: 0.6740080238356805

H1 Phase Mean: 6.3468539075927675
H3 Phase Mean: -23.81263086571408
H5 Phase Mean: 18.509026664721087
H7 Phase Mean: 36.540960598597565

H1 Magnitude Standard Deviation: 0.0032446927759625373
H3 Magnitude Standard Deviation: 0.17401453819816998
H5 Magnitude Standard Deviation: 1.247745262225366
H7 Magnitude Standard Deviation: 0.41132536826138627

H1 Phase Standard Deviation: 0.21724086241828489
H3 Phase Standard Deviation: 7.8160218943268625
H5 Phase Standard Deviation: 68.09812987436116
H7 Phase Standard Deviation: 86.95052720680135

H1 Magnitude Variance: 1.0528031210383475e-05
H3 Magnitude Variance: 0.030281059504322357
H5 Magnitude Variance: 1.5568682394058473
H7 Magnitude Variance: 0.16918855857536502

H1 Phase Variance: 0.04719359230424018
H3 Phase Variance: 61.09019825259688
H5 Phase Variance: 4637.355292385361
H7 Phase Variance: 7560.394181540703
`

***
`
Frequency = 10000000
Samples = 20
Port = COM5
FS = 7956
N = 1920
F_IF = 300
T = 0.00012569130216189038


Measurement 1
Ref: (174299.40100327402+158658.96887149572j)
Meas: (134974.7825497745+126993.41144956068j)
H1: (0.7861808919714025+0.012959090908538163j)
H3: (1.113612315701121-0.2228928208867544j)
H5: (0.5947383843939061+0.5919735391348572j)
H7: (0.4858789990674115-0.2513967986011775j)


Measurement 2
Ref: (-240045.77121496142+70729.89401725154j)
Meas: (-180462.73925106757+46296.33933589331j)
H1: (0.7440172950222279+0.02636132707526175j)
H3: (1.3273941283683128-0.49460986719217304j)
H5: (0.4837048227093279+0.6958727121050517j)
H7: (0.5404517793068131-0.2153153241569462j)


Measurement 3
Ref: (-21059.13152195967-249082.05242474476j)
Meas: (-14773.929948392282-193987.50354108808j)
H1: (0.7782612580321909+0.006486120646695473j)
H3: (1.5519148108771534-0.35331076745143686j)
H5: (1.1172669946452594+1.2611033246116896j)
H7: (0.06948161464660008+0.19726983377031165j)


Measurement 4
Ref: (235198.84767369457+52683.53920554354j)
Meas: (177972.48170845574+43732.26643030931j)
H1: (0.7601964524362135+0.015656653342025716j)
H3: (0.981498223127804-0.3165180299524763j)
H5: (2.2795064451208185+1.0498052116099346j)
H7: (0.7835183573978923+0.49319608394557424j)


Measurement 5
Ref: (-152332.33838440667+196366.8101793845j)
Meas: (-120402.20795264508+146343.32647959024j)
H1: (0.7622127775151524+0.021859871346726494j)
H3: (1.2052818255601627-0.23962368634330838j)
H5: (1.217624216584874+1.350209127886946j)
H7: (-0.1674124835428142+1.8329079150777878j)


Measurement 6
Ref: (-134132.2373398744-204241.0973947508j)
Meas: (-98615.96051080067-158712.5064273347j)
H1: (0.7644673127974876+0.019211366262609848j)
H3: (1.4291139289140924-0.32417887170104565j)
H5: (0.21100411360534893+0.6531122677072756j)
H7: (1.5467245813699861-0.01452738091625905j)


Measurement 7
Ref: (228254.70677993773-76443.1608294565j)
Meas: (173710.88810867164-58222.87808723678j)
H1: (0.761101153443379-0.00018356776809034056j)
H3: (1.1552916738287906-0.4681985351059517j)
H5: (0.41701127679653827+0.4979546047859747j)
H7: (0.5401266417969005+0.049516376536823246j)


Measurement 8
Ref: (15109.722165995276+241076.92731607362j)
Meas: (8070.964380322081+188682.54839824696j)
H1: (0.7816929228884897+0.015514543615963829j)
H3: (1.3216088357415585-0.26464689064444963j)
H5: (0.89012761103403+0.9966874811998647j)
H7: (0.07119187242943828-0.057246784959977946j)


Measurement 9
Ref: (-237827.54376270028-50430.81289444589j)
Meas: (-177053.43143452558-43328.76206474509j)
H1: (0.7493973764392495+0.023277552727334342j)
H3: (1.2271231658437785-0.2125980115378302j)
H5: (1.7253543327396144+1.0315248917826345j)
H7: (0.9690249607921212+0.5888849741309945j)


Measurement 10
Ref: (115005.22416642221-219999.90372849963j)
Meas: (88350.15177085422-168514.55421650747j)
H1: (0.7664588432440995+0.0009244580828584774j)
H3: (1.2092861150709457-0.8348414218054139j)
H5: (0.20843310022685324+1.2669627756825006j)
H7: (0.356026565439723+0.24944914677611557j)


Measurement 11
Ref: (202524.84584252385+112099.6384724839j)
Meas: (158624.0894553163+90343.48250250879j)
H1: (0.7885537052996417+0.009613127782826117j)
H3: (1.060116229836331-0.20684323242320274j)
H5: (0.9809305875867121+0.6142890448715885j)
H7: (0.4647420626646469+0.146642400872477j)


Measurement 12
Ref: (-167302.85721473524+179638.03970348867j)
Meas: (-131604.91227080746+137060.01597851416j)
H1: (0.7739630803753988+0.011794147546825697j)
H3: (1.2755579511844135-0.2290274682008499j)
H5: (1.264204995728437+1.1725610912653461j)
H7: (0.9707847379154003+1.6052805883142038j)


Measurement 13
Ref: (-162772.01141701767-169812.5101917995j)
Meas: (-123289.16379745606-134308.4467204107j)
H1: (0.7748868990238448+0.016728657824691948j)
H3: (1.301132531149586-0.17806980709059642j)
H5: (0.648140252985538+0.6324075105871242j)
H7: (0.3207319160110558-0.46567985917998433j)


Measurement 14
Ref: (165770.5886563001-167405.4233837644j)
Meas: (127860.27469872049-132912.82112499897j)
H1: (0.7827442531467477-0.011324011339860192j)
H3: (1.1035749805781343-0.5013601805004013j)
H5: (1.1673300624071783+1.3742979268577094j)
H7: (0.8413153056919325+1.7897674174273017j)


Measurement 15
Ref: (166011.71148225217+164898.90172383457j)
Meas: (130191.25237947727+131962.46763577018j)
H1: (0.7921921770255166+0.008016589180162912j)
H3: (1.0607646857630155-0.19352381791870946j)
H5: (0.6768371414345329+0.6393856439258176j)
H7: (0.5551226233462425-0.3800992971304012j)


Measurement 16
Ref: (-165191.40146528766+173839.41734122016j)
Meas: (-131045.243728131+135139.7834808696j)
H1: (0.7849325333908252+0.007944909749040973j)
H3: (1.1527056081073423-0.20393707927807808j)
H5: (1.093949526267405+1.1335353161392152j)
H7: (1.7253643422151683+1.4829932985997305j)


Measurement 17
Ref: (-168408.48338128513-159541.43968933544j)
Meas: (-128745.61868216211-126371.35347826805j)
H1: (0.7775417437828167+0.01378329767002123j)
H3: (1.3632258272851845-0.20062040248992954j)
H5: (0.7532698911477788+0.6669399060817676j)
H7: (0.25423373498485796-0.19853785075095995j)


Measurement 18
Ref: (134419.49547089188-201482.35809893408j)
Meas: (105026.63844036157-162189.89899115555j)
H1: (0.7976993957717463-0.010917640122276837j)
H3: (1.166052941573132-0.5026563401721277j)
H5: (0.4842188606075642+1.5880842273934626j)
H7: (-0.34920927112233535+0.6518257181161324j)


Measurement 19
Ref: (182756.78743769258+153871.48017670173j)
Meas: (142058.05275334403+122794.04727072778j)
H1: (0.7859030285076445+0.010210209016396157j)
H3: (1.0921422178138316-0.14689284441249598j)
H5: (0.7153769129741648+0.6780875353854312j)
H7: (0.22895339700328618-0.2065291243917541j)


Measurement 20
Ref: (-126502.06075009378+203998.59029200126j)
Meas: (-101568.45136063747+161356.11418911797j)
H1: (0.7942809952433534+0.005344491087694529j)
H3: (1.0839849722247032-0.26142112094794834j)
H5: (0.5929001559326178+1.605735217205891j)
H7: (-0.019523600440857432+0.031933793203810804j)


H1 Magnitude Mean: 0.7754644777801061
H3 Magnitude Mean: 1.2596883612394603
H5 Magnitude Mean: 1.3563047358044555
H7 Magnitude Mean: 0.8557821588793751

H1 Phase Mean: 0.7592532415326654
H3 Phase Mean: -14.551988048857142
H5 Phase Mean: 49.45651663217445
H7 Phase Mean: 21.635779206770387

H1 Magnitude Standard Deviation: 0.014785394892841402
H3 Magnitude Standard Deviation: 0.15168824509173456
H5 Magnitude Standard Deviation: 0.5049581046334292
H7 Magnitude Standard Deviation: 0.6810436764816783

H1 Phase Standard Deviation: 0.7547122121044268
H3 Phase Standard Deviation: 7.039281627462224
H5 Phase Standard Deviation: 14.491984448732095
H7 Phase Standard Deviation: 54.52749011727093

H1 Magnitude Variance: 0.0002186079021372606
H3 Magnitude Variance: 0.023009323699010133
H5 Magnitude Variance: 0.2549826874349852
H7 Magnitude Variance: 0.46382048927568087

H1 Phase Variance: 0.5695905230995574
H3 Phase Variance: 49.551485830727216
H5 Phase Variance: 210.0176132622929
H7 Phase Variance: 2973.2471784890786
`


Python script output for all data points taken on the STDEV vs W_IF graphs for the old (modified) board: