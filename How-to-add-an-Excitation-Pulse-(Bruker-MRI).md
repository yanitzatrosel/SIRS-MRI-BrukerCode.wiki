In MRI, the idea of an excitation pulse is to tip the net magnetization from equilibrium. 

# Goal
* Add a $90^\circ$ excitation pulse.

# Steps
Note: Remember to keep consistent with the changes in the name of the new pulse.

Click on each file name to redirect to the full respective file. 

### Modify **[parsDefinition.h](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/parsDefinition.h)** file
Add the following changes:

<img width="335" alt="Screenshot 2023-12-13 at 8 47 33 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/687dff0d-6f71-4856-b4cf-2e14ffcd35b2">


<img width="289" alt="Screenshot 2023-12-13 at 8 49 35 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/a5477d45-8e0b-4601-b3be-955e0edd9ddb">


<img width="366" alt="Screenshot 2023-12-13 at 8 50 02 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/c740b8aa-40c9-40eb-9507-2f2bc30cb585">

Note: 'relations backbone;'means that this pulse can be edited. Otherwise, write instead 'editable false;'. 

<img width="173" alt="Screenshot 2023-12-13 at 8 50 45 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/deffa017-7561-44d4-893b-057bd78318dc">

### Modify **[parsRelations.h](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/parsRelations.c)** file
Add the following changes:

<img width="503" alt="Screenshot 2023-12-13 at 9 05 42 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/b8b98bc1-2642-4fcf-9847-8ffa7fc10acf">

<img width="800" alt="Screenshot 2023-12-13 at 9 06 09 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/f706ca61-edce-4327-ae0c-6211b1d239d8">

Note: In Exc2PulseAmplRel(void), it was erased 'HandleRFPulseAmplitudes();' and replace with 
* STB_UpdateRFShapeAmplitude("Exc2PulseAmpl",Yes);
* ATB_SetRFPulse ("Exc2Pul","ACQ_RfShapes[6]"); (Note:The number 6 must match the number that was assigned to the pulse, for example, p6:sp6).

### Modify **[yourNamePPG.xml](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/ytEPI.xml)** file
Include the following changes:

<img width="501" alt="Screenshot 2023-12-13 at 9 14 41 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/1c9c9647-5d70-4048-ac8f-622c079dcd43">


### Modify **[parsLayout.h](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/parsLayout.h)** file
Add the following lines in parclass:

<img width="316" alt="Screenshot 2023-12-13 at 9 42 34 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/b5b6924e-2fd9-4604-bbb7-7f294bc5f8f4">


### Modify **[initMeth.c](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/initMeth.c)** file
Here, we can change the default flip angle and the shape of the pulse:

<img width="576" alt="Screenshot 2023-12-13 at 9 44 18 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/3725fd60-185d-4fb8-b3a0-67cf20df97fd">

Other pulse shapes can be: bp32, bp, gauss512, gauss, HalfGauss, termite, sech, sinc10H, sinc3, sinc7H, sinc, calculated.


### Modify **[backbone.c](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/backbone.c)** file
Add the following changes:

<img width="603" alt="Screenshot 2023-12-13 at 9 48 34 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/f33848f2-5a6a-4df2-9cd0-06697f69adce">

Also, every minute/second added in the main ppg needs to be added here too:

<img width="414" alt="Screenshot 2023-12-13 at 9 49 12 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/02d8edf0-d86c-4e8e-9c44-540398a59ec6">


### Modify **[BaseLevelRelations.c](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/BaseLevelRelations.c)** file
Add the following:

<img width="536" alt="Screenshot 2023-12-13 at 9 53 05 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/ad6723e2-40a2-4823-8194-882868c815d4">



### Modify **yourNamePPG.ppg** file

In my case, I am adding the SIRS preparation pulses before the EPI sequence, which it is [here](https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/blob/main/ytEPI.ppg).

<img width="507" alt="Screenshot 2023-12-13 at 9 55 15 PM" src="https://github.com/yanitzatrosel/SIRS-MRI-BrukerCode/assets/141436347/ea01e479-12cb-49ad-9111-a495ffda71a5">
