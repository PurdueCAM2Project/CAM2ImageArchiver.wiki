In CAM2ImageArchiver.py, there is a function named archive() and it is what user need to download images. The function takes in a list of camera objects, duration of entire parsing process, time interval to parse image, result path and a flag to remove result folder if parsing fail. For example, user has a list of camera objects that they want to parse image from. 

camObj1 = {...}     
camObj2 = {...}    
camObj3 = {...}    
camList = [camObj1, camObj2, camObj3]   
archiver = CAM2ImageArchiver()    
archiver.archive(camList)     

Above will generate a list of image folders if parse successfully. 

What might went wrong if parse fail?   
Wrong URL, Website down, Camera get migrated to other place

Technical Details about How Archiver works.

