24.0612,0619,0622

E3 (AI) / 7 AI basic examples / 7.2 JNano ([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY))

This is the big goal I have had for 6 months (I had a lot of other goals along the way): To get a copter in the air that has a CC that does object recognition and sends a simple command to the copter to land. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1bb8d34b-6472-4ed1-b0dd-490cf14b9ff4)

There are 3 basic stages (there were a lot of small problems, so the docs are perhaps still a bit chaotic):
- [E3 7.1 Config object recog](7.1-Config-object-recog)
- [E3 7.2 Kitchen flight test](7.2-Flight-1-kitchen-test)
  - **GET OBJRECOG RUNNING ON NANO** (see doc 2.3-4_10_lines_v03_24.0609.docx in same gdrive dir) 
  - Connect Jnano/6c (via USB-ttl)
  - Add camera
  - Write python pymavlink script
  - Add battery power for Jnano, test
  - Kitchen test (with RC, QGC, etc)
- [E3 7.3 Field flight test](7.3-Flight-2-field-test)
  - Auto startup for Jnano (this took several days to find a hack that worked)
  - Physical mount of camera, Jnano, etc
  - Kitchen test (with RC, QGC, etc)
  - Flight test


<!--
[7.1 Config object recog](7.1-Config-object-recog)
[7.2 Kitchen flight test](7.2-Flight-1-kitchen-test)
[7.3 Field flight test](7.3-Flight-2-field-test) -->