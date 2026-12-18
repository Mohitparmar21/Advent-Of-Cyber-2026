<img width="1905" height="462" alt="17" src="https://github.com/user-attachments/assets/27e1c275-727f-4f9a-94be-a9df89fd3cb6" />

**Day : 17 Unwrap the Evidence**
**The GET Bandits blacked out Wareville. Revive their corrupted evidence file and uncover the secrets hidden inside.**

**Task : 1 Introduction**

**The Story**

<img width="960" height="150" alt="story 17" src="https://github.com/user-attachments/assets/cc606b13-b49f-404a-9b69-92df06d3ccd6" />

The lights are out across Wareville. The GET Bandits have cut the power, and McSkidy's SOC hall is running on a dying backup generator. In the dark, she manages to recover a single file the bandits left behind on a machine at the power grid, but it is damaged, and nothing will open it.

That file is the only lead. Hidden inside it is the intel McSkidy needs to strike back and switch the town's power back on. Your job, as her last line of defence, is to bring that file back to life and pull out every secret it is hiding.

This is digital forensics: the art of examining a file the way a detective examines a crime scene, looking for what was left behind, what was hidden, and what it can tell us about what happened.

**Learning Objectives**

Understand how a computer really identifies a file, and why a file can appear "broken"
Repair a corrupted file by hand and open it
Read the hidden information a file remembers about itself
Uncover and extract data secretly hidden inside a file


**Task : 2 Bringing the Evidence Back to Life**

When attackers want to hide what a file contains, one of the simplest and most effective things they can do is deliberately corrupt it. A corrupted file refuses to open, and to a casual observer it looks like useless junk. But a forensic investigator knows that the data is usually still intact, and that a corrupted file can often be repaired and read. There are several ways an attacker can corrupt a file. They might tamper with bytes deep inside it, or they might damage the magic bytes at the very start. In this task, we will focus on the second and most common case. To understand it, we first need to understand how a computer decides what a file actually is.

<img width="600" height="400" alt="17Day" src="https://github.com/user-attachments/assets/8e2bbc18-31e6-4deb-bb69-55fe167357c6" />

**How a Computer Knows What a File Is**

Here is something that surprises most people: the name of a file, including its extension like .jpg, is really just a label, and anyone can rename it. Different systems decide what a file is in different ways, and forensic tools in particular look inside the file rather than trusting its name. What they read are the very first few bytes of the file, a hidden signature called the magic bytes (sometimes called a "file signature"). Every file type begins with its own unique signature, and this is what lets an investigator identify a file no matter what its name says.

You do not need to become an expert in bytes or hexadecimal to work with this. Just hold on to one simple idea: the start of a file is its ID card, and each file type has a different ID. Here are a few common ones:

File Type	  Magic Bytes          (Hex)	Readable Marker
JPEG image	  FF D8 FF	           JFIF / Exif
PNG image	    89 50 4E 47         	PNG
PDF document	25 50 44 46           %PDF
ZIP archive	  50 4B 03 04	           PK

The attacker's trick is now clear. If you damage those first few bytes, every program checks the signature, fails to recognise it, and refuses to open the file, even though all the real data inside is perfectly intact. The investigator's job is to work out what the file really is and restore that signature.

**Two ways to identify the file:** notice that the table above has two useful columns, "Magic Bytes" and "Readable Marker". Sometimes an attacker only damages part of the signature, so a few of the original magic bytes survive, and you can match those surviving bytes directly against the table. Other times the attacker wipes the whole signature, and no magic bytes are left at the start. In that case, you identify the file from the readable marker on the right-hand side (like JFIF or %PDF), find that file type in the table, and restore its full signature. Keep both approaches in mind, you will need them.

**Walking Through an Example**

Let's see how this works on an example corrupted file. Suppose we recover a file with no extension and try to open it, but it will not open. Our first step is to ask the system to identify it, using the file command. The file command inspects the actual contents of a file and reports what type it is, which is why it is one of the first commands a forensic investigator runs, it reveals what a file truly is regardless of its name.


Identifying the File : 

**user@tryhackme:~$ file suspect_file
suspect_file: data**

The system says data, which is its way of saying "I have no idea what this is." That confirms the file has been tampered with. To see the damage for ourselves, we look at the raw bytes using xxd. The xxd command displays a file as raw hexadecimal on the left and any readable text on the right. Investigators use it to inspect the exact contents of a file byte by byte, which is essential when a file has been tampered with. We only need the first couple of lines:


Inspecting the Raw Bytes :

**user@tryhackme:~$ xxd suspect_file | head -2
00000000: 0050 4446 2d31 2e37 0a25 c3a4 c3bc c3b6  .PDF-1.7.%......
00000010: c39f 0a32 2030 206f 626a 0a3c 3c2f 4c65  ...2 0 obj.<</Le**

In this example, only the first byte was wiped to 00. The rest of the signature survived: the bytes 50 44 46 are still there, and the readable text on the right clearly shows PDF. Checking the table, %PDF belongs to a PDF document with the signature 25 50 44 46, so the missing first byte must be 25. Here we were lucky that most of the signature survived. (In the real evidence, you may not be so lucky, remember the two approaches above.)

Now we repair it using a hex editor called hexedit. A hex editor lets you view and directly change the individual bytes of a file. Forensic investigators and malware analysts use hex editors to examine and, when needed, repair files at the byte level.


Opening the Hex Editor :

**user@tryhackme:~$ hexedit suspect_file**

Tip for using hexedit: the cursor starts on the very first byte. Use the arrow keys to move to the byte you want to change, then simply type the new hex value over it (for example, type 25 to set the first byte to 25). When you are finished, press Ctrl + X to exit, then press Y to save your changes. If you ever want to leave without saving, press Ctrl + C.

After restoring the missing byte, running file again confirms the repair:

Confirming the Repair :

**user@tryhackme:~$ file suspect_file
suspect_file: PDF document, version 1.7**

The file is recognised again, and it will now open normally. That is the whole technique: find whatever the file leaves behind (surviving magic bytes, or the readable marker), identify the true type from the table, and restore the correct signature.

**Now help McSkidy**

McSkidy stares at the file she pulled from the bandits' machine, sitting on the Desktop with no extension and named grid_dump. She double-clicks it. Nothing. It refuses to open, exactly like the corrupted file in our example. She recognises the trick at once.

Getting started: open the terminal from the Desktop (or from the applications menu). By default, the terminal opens in your home folder, so before running anything, move into the Desktop folder where the evidence is:


Move to the Desktop :

**user@tryhackme:~$ cd Desktop
user@tryhackme:~/Desktop$ ls
grid_dump**

Now apply what you have just learned to the real evidence. Use file to see how the system identifies it, then xxd to inspect the first bytes. Important: unlike the example, the whole signature at the start of this file has been wiped, so you will not find surviving magic bytes to match. Instead, look at the readable marker on the right-hand side, match that file type against the table, and restore its full signature in hexedit. Once repaired, open the image and study the picture closely, the bandits were working in a hurry and something in the image itself may give them away.

**Answer the questions below**

1. When you first run the file command on the evidence (before repairing it), what does the system report the file type as?

Ans : data

2. What type of file is the evidence? 

Ans : JPEG

3. What is the full magic byte signature (in hex) you restored to revive the evidence file?

Ans : FF D8 FF

4. What did the bandits name this operation?

Ans : OPERATION-BLACKOUT


**Task : 3 What the File Remembers**

Repairing a file is only the beginning. A file quietly records a great deal of information about itself, and a forensic investigator knows to look for it. For a photograph, this can include the exact moment it was taken, the device that took it, and sometimes even the location where it was captured. Attackers and careless users alike often forget that this information is riding along inside their files, and it has cracked many real investigations.

<img width="600" height="400" alt="Da17" src="https://github.com/user-attachments/assets/7ef6a327-0671-41d6-9833-fc9ed1ba151d" />

This hidden information is called metadata, which simply means data about data. For photos it is stored in a standard called EXIF (Exchangeable Image File Format), which cameras and phones automatically write into every picture.

**Walking Through an Example**

To read metadata we use a tool called exiftool. The exiftool command reads and displays the hidden metadata inside a file. It is a standard tool in real investigations, where photo metadata has been used to establish timelines and even place a suspect at a scene. Running it on a file with no options shows everything it can find, which is often a long list:


Reading All Metadata From an Example Photo : 

**user@tryhackme:~$ exiftool seized_photo.jpg
ExifTool Version Number         : 12.76
File Name                       : seized_photo.jpg
File Size                       : 60 kB
File Type                       : JPEG
MIME Type                       : image/jpeg
[... many fields ...]
Date/Time Original              : 2021:08:04 14:12:09
[... many fields ...]
GPS Position                    : 40 deg 41' 21.12" N, 74 deg 2' 40.20" W
Image Size                      : 800x600**

That is a lot to read through. A handy investigator's habit is to ask exiftool only for the specific fields you care about. Here we ask for just the original date and time, and the GPS position, by adding the -DateTimeOriginal and -GPSPosition options:


Filtering For What Matters :

**user@tryhackme:~$ exiftool -DateTimeOriginal -GPSPosition seized_photo.jpg
Date/Time Original              : 2021:08:04 14:12:09
GPS Position                    : 40 deg 41' 21.12" N, 74 deg 2' 40.20" W**

The Date/Time Original tells us the precise moment the photo was captured, and the GPS Position gives its location. However, notice the position is shown in degrees, minutes, and seconds (the "deg" format). Most online map services will not accept that format if you paste it directly. To get coordinates that are ready to paste into a map, ask exiftool to show them in decimal form using the -c option with "%.6f":

Getting Map-Ready Decimal Coordinates :

**user@tryhackme:~$ exiftool -c "%.6f" -GPSPosition seized_photo.jpg
GPS Position                    : 40.689200 N, 74.044500 W**

This gives clean decimal numbers. One last thing to know: a map expects the two numbers written as latitude, longitude, and for any coordinate marked West or South you must put a minus sign in front of it. So 40.689200 N, 74.044500 W becomes 40.689200, -74.044500. Pasting that into an online map service drops a pin exactly on the location, in this case, New York City.

**Now Help McSkidy**

The file McSkidy repaired opened and gave up its first clue, but she is certain it holds more. She wants to know exactly when the bandits were active, and where they were operating from. Everything she needs is hidden in the evidence, waiting to be read.

Read the date and time to learn when the bandits struck. Then get the location in map-ready form using the -c "%.6f" option shown above, remember to write the coordinates as latitude, longitude and to add a minus sign for any West or South value. Paste the result into an online map service such as Google Maps, and it will drop a pin on the city you are looking for.

**Answer the questions below**

1. What is the original date and time the grid_dump photo was taken? (Format: YYYY:MM:DD HH:MM:SS)

Ans : 2026:12:15 03:47:22

2. Paste the GPS coordinates into a mapping service. Which city do they point to?

Ans : London


**Task : 4 The Bandits' Hidden Stash**

Skilled attackers rarely leave important information sitting in the open. They hide it. One of their favourite techniques takes advantage of a simple fact: every file is really just a long stream of bytes, so readable notes, or even an entire second file, can be tucked away inside something as innocent as a photo. A casual glance would never find it. A curious forensic investigator, however, knows to look, and knows the tools that reveal what is hidden.

<img width="600" height="400" alt="7teen" src="https://github.com/user-attachments/assets/bb08ac3b-8ed7-4ec0-8d10-d02fdcfda75d" />

**Finding Hidden Text**

The first tool is strings. The strings command scans through a file's raw bytes and prints out anything that forms readable text, ignoring the rest. It is one of the first tools an analyst reaches for on a suspicious file, because hidden messages, file names, and other clues often sit in plain sight among the raw data. Let's run it on an example image and read through the output:


Reading the Readable Text in a File :

**user@tryhackme:~$ strings captured_image.jpg
JFIF
Exif
[... many lines of file data that are not useful to us ...]
secret_note.txt
secret_note.txt
REDACTED SECRET NOTE**

Most of that output is just the raw data of the image, patterns and fragments that mean nothing to us right now. But two things stand out to a careful eye. First, there is a readable note left behind in the file. Second, and this is the important clue, we can see a file name, secret_note.txt, sitting inside the image. A normal photo does not contain another file's name. Seeing one here strongly suggests that a whole file has been hidden inside this image. (You may notice the name appears more than once, sometimes with a few odd characters attached. That is simply the internal record-keeping of the hidden file, and the repetition is another hint that something is tucked inside.)

**Finding a File Hidden Inside Another File**

That file name is our lead. To confirm whether a file really is hidden inside, we use binwalk. The binwalk command searches through a file looking for the signatures of other files buried inside it, and investigators and malware analysts use it constantly to pull concealed data out of innocent-looking files. Let's scan the example image:

Scanning for Hidden Files :

user@tryhackme:~$ binwalk captured_image.jpg

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
12            0xC             TIFF image data, little-endian
54321         0xD431          Zip archive data, name: secret_note.txt

Let's read this. The first line confirms the file begins as a JPEG image. The second line, the TIFF data, is just part of the photo's own metadata, nothing hidden, that belongs to a normal image. But the third line is the smoking gun: binwalk reports the exact type of the buried file, a Zip archive. Notice that the file inside the zip happens to be called secret_note.txt, but the hidden file itself, the thing concealed in the image, is a Zip archive. Always trust what binwalk reports in the description column.

When a hidden archive is not protected, we can extract it directly with the unzip command, which unpacks the contents of a compressed archive:


Extracting the Hidden Archive :

**user@tryhackme:~$ unzip captured_image.jpg
Archive:  captured_image.jpg
warning [captured_image.jpg]:  54321 extra bytes at beginning or within zipfile
  (attempting to process anyway)
 extracting: secret_note.**
 
The hidden file is extracted and can now be read. That warning about "extra bytes at beginning" is completely normal, it is simply unzip noticing the image data sitting in front of the hidden archive, a reminder that we really did pull one file out of another.

In this example the archive opened freely. But attackers often lock a hidden archive with a password. When that happens, binwalk will describe the archive as encrypted, and unzip will refuse to open it until you supply the password using the -P option, like this: unzip -P thepassword file.jpg. So if an archive is locked, the investigator's next job is to find that password, and a locked archive is a strong hint that the password is hidden somewhere nearby.

**Now Help McSkidy**

McSkidy thinks like the adversary. She suspects the bandits hid far more than a stray line of text inside the evidence, and she is determined to dig it out. Apply these tools to the real evidence and see what the GET Bandits tried to keep buried. Read the file's text carefully, confirm what is hidden inside, and notice whether it will give up its contents as easily as the example did, it may demand a key you have already come across.

**Keep Digging**

Every tool you used today, from xxd and hexedit to strings and exiftool, comes down to reading what a file is really made of. If you enjoyed pulling secrets out of the bandits' evidence, these rooms are the perfect next step:

Data Representation: Learn how computers store data as binary and hexadecimal, the same hex you used to restore the magic bytes.
Data Encoding: Discover how bytes become readable text, which is exactly what xxd and strings reveal inside a file.
Intro to Digital Forensics: Solve another case by reading document and photo metadata to track down where the evidence came from.
Thirsty for More?

Enjoyed today's Advent of Cyber room? Keep your cyber learning journey going with a matching mobile exercise in the TryHackMe app! Check it out here.

**Answer the questions below**

1. What password did you find hidden inside the file?

Ans : bl4ck0ut

2. According to the binwalk output, what type of file is hidden inside the image?

Ans : ZIP

3. According to the recovered note, what is the IP address of the GET Bandits' control server?

Ans : 10.10.13.37

4. According to the note, what must be disabled to restore the power?

Ans : grid lockout


