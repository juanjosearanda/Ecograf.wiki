The progression of computing capabilities, as evidenced by the Image Capture, Development of EcoGraf, and the subsequent EcoSeg, illuminates the transformative impact on these technologies. Commencing with the introduction of Digital Image Processing on the NEC 9801-F, applications like the Ventriculographic Image Analysis System, IMICID Imaging Package, and the initial iteration of EcoGraf were developed. This early stage focused on studying the Diastolic Function (DF) of the Left Ventricle (LV) due to its pivotal role in diagnosing heart transplant rejection.

During this phase, sequences featuring the movements of baseball pitchers and weightlifters were captured and analyzed, with limitations on the number of frames processed without restrictions. The development continued, with EcoGraf 2.0 emerging on the PC-XT in 1988, programmed for DT-2803 and EyeGrabber digitizer cards. By 1991, EcoGraf 3.0 was created on PC-AT, expanding its scope to include Systolic Function (SF), Calculation of Pulmonary Artery Hypertension (CHAP), and Aortic Artery Pressure Gradient (POAG).

In 1992, a sequencer named VideoSec was constructed, featuring significant storage capacity for frames. Subsequently, EcoSeg was developed to explore Contractility (CS), employing manual contour marking and cubic splines for seamless representation. Although VideoSec incurred high costs due to memory prices, technological advancements continued.

By January 1994, the availability of the ImageNation Corp. Cortex-I digitizing card marked a notable enhancement. Capable of capturing images in 1/30 or 1/60 of a second with 256 gray levels per pixel, it facilitated capturing sequences at a maximum frequency of 15 frames/s on a 386 DX-33 MHz computer. The study revealed that the transfer speed between the card and computer memory determined the frame capture frequency.

Efforts to overcome this limitation resulted in the completion of a continuous acquisition digitizer, akin to the design proposed by Bush, Evans, and Smith [Bush94], named EcoSeg. This recent development promises to further advance the capabilities of image processing technologies.

Reference:

[Bush94] Bush, Smith, y Evans, “Frame Grabber for Secuential Video Image Digitization and Transfer to Microcomputer System” Medical & Biological Engineering & Computing, July 1994


*****
Image Capture, Development of EcoGraf and EcoSeg exposes the evolution of the computing means used and how it influenced the development of EcoGraf and EcoSeg. 

In the familiarization stage with Digital Image Processing, on NEC 9801-F, applications were developed such as the Ventriculographic Image Analysis System, the IMICID Imaging Package and the first version of EcoGraf, which studied Diastolic Function (DF) of the LV due to its importance in the diagnosis of heart transplant rejection. 

Sequences with the movements of baseball pitchers and weightlifters were also captured and analyzed, from their storage in the machine's memory. The number of frames to be captured without processing was limited to 4. A lot of time was spent transferring the frame from the digitizer's memory to the machine's memory. 

In 1988, EcoGraf 2.0 was created on PC-XT to study DF. It was programmed for the DT-2803 and EyeGrabber digitizer cards. In 1991, version 3.0 of the equipment was made on PC-AT. Systolic Function (SF), Calculation of Pulmonary Artery Hypertension (CHAP) and Aortic Artery Pressure Gradient (POAG) were incorporated. At the end of 1991, in an experimental station with PC-AT and DT-2803, sequences were obtained with 125 milliseconds between frames -8 frames/s. In 1992, a sequencer was built: VideoSec, which stores 40 frames of 256 lines, with 256 pixels per line and 256 possible gray levels per pixel. A computer was completed with an AT motherboard. 
EcoSeg was developed, which studies the CS, although the marking of the contours is manual and cubic splines are used to represent them, advised by the need to smoothly join all the points of the layout. VideoSec has a high cost due to the prices of the memories it uses.
Since January 1994, the ImageNation Corp. Cortex-I digitizing card was available, which has two working modes: 484 lines of 512 pixels, with the possibility of capturing the image in 1/30 of a second; or 242 lines of 256 pixels, with the possibility of capturing the frame in 1/60 of a second; and with 256 possible gray levels per pixel, and an input LUT. This card was placed in a 386 DX-33 MHz compatible, without arithmetic coprocessor, with 8 Mbytes of RAM, 5¼" and 3½" floppy disks and a hard disk expanded to 120 Mbytes with double the space of MSDOS V 6.20. Programming in Borland PASCAL V 7.0 and the Assembler that it incorporates, sequences of up to 63 frames of 242 lines with 256 pixels per line were captured at a maximum frequency of 15 frames/s. To analyze the causes of such a low frequency compared to the possibilities of the Cortex-I, the transfer speed between the memory of the card and that of the computer was measured. In one test, MSDOS V6.20 was used with the QEMM V6.0 expanded memory handler and in another, Windows V3.1 with fixed extended memory was used, obtaining:
Time Frequency
MSDOS V6.20 QEMM V6.0 3.10 s 20.3412 frames/s
Windows V3.1 4.01 s 15.7107 frames/s
Therefore, the limitation is in the time it takes to execute the transfer and not in the capabilities of the Cortex-I. This frequency is within the real-time parameters (greater than 12 frames/s), and although it is below the NTSC standard, it is possible to study the CS by reconstructing the movement of the ventricular walls.
The design of a continuous acquisition digitizer similar to that of Bush, Evans and Smith [Bush94] was recently completed and was named EcoSeg.
