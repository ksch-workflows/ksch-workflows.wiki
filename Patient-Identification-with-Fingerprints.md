Using fingerprint scanners proofed useful in the Civil Service when trying to cope with the refugee-crisis. It allows quick and reliable identification of people how might not have proper documents.


- [How to Build an Automated Fingerprint Identification System](https://www.researchgate.net/publication/260739557_How_to_Build_an_Automated_Fingerprint_Identification_System)
- [Human Identification and Fingerprints: A Review](https://www.omicsonline.org/human-identification-and-fingerprints-a-review-2155-6180.1000123.php?aid=2581)
- [Microsoft Fingerprint Reader in Linux with libfprint](https://www.youtube.com/watch?v=QdRLVU-Ce_U) (8 sec, proof of concept)
- [Secugen Hamster Pro 20 (HU20)](https://www.amazon.de/Secugen-Hamster-Pro-20-HU20/dp/B00KMRM43M/ref=pd_sbs_147_10?_encoding=UTF8&pd_rd_i=B00KMRM43M&pd_rd_r=de2899bd-b84f-11e8-9b4f-a73242c6a7d3&pd_rd_w=IQ7US&pd_rd_wg=ASL8Y&pf_rd_i=desktop-dp-sims&pf_rd_m=A3JWKAKR8XB7XF&pf_rd_p=946762da-975a-438a-9e2b-a585cbe769b5&pf_rd_r=KR2CH4PF8KZZ0ZPZNA0F&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&psc=1&refRID=KR2CH4PF8KZZ0ZPZNA0F)
- [SourceAFIS](https://en.wikibooks.org/wiki/SourceAFIS)
- [Automated fingerprint identification](https://en.wikipedia.org/wiki/Automated_fingerprint_identification)
- [Fingerprint scanner commandline tool for Linux based on libfprint ](https://github.com/ulif/fpscan)
- [How do I connect a biometric fingerprint scanner with any application using JavaScript?](https://www.quora.com/How-do-I-connect-a-biometric-fingerprint-scanner-with-any-application-using-JavaScript)

## Hardware

## Technical implementation

- https://sourceafis.machinezoo.com/
- https://github.com/robertvazan/sourceafis-java
- [libAFIS wiki](https://github.com/Simprints/libAFIS/wiki)

In order to be able to use fingerprints for patient identification, there needs to be a connection from the Registration application to the finger print scanner. This is not possible from the web application (see [whatwebcando.today](https://whatwebcando.today/)). So there would need to be a dedicated client program for the Registration which is not implemented as a web application but as a native desktop app. This could register the patient via fingerprint and then print out a label with a bar code for the current visit. This bar code can then be scanned during all interactions with the patient, e.g. examination from the doctor or entering of lab results.

The desktop application could communicate with a REST endpoint with the K.S.C.H. Workflows server application.


