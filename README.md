# Sprint-Call-Data-Record
CDR specifies charging functionality and charging management for cellular service providers.
## Project Overview
The Sprint-Call-Data-Record project is designed to handle CDR files that contain CDR records, providing a comprehensive solution for offline charging and billing management. The project enables the processing of large CDR files, facilitating customer billing and inter-operator settlement.

### Project Description
The project aims to provide a robust and efficient system for managing CDR records, which contain descriptions of charging events such as voice calls and SMS messages with all relevant data. The system processes CDR files, generating billing information for subscribers and inter-operator accounting.

### CDR File Format
The CDR files contain a header section followed by a variable sized CDR data section. The CDR data section contains zero or more concatenated CDR records. Each CDR record is encoded on a single line and composed of the following fields separated by `|`:
* MSISDN: unique number identifying a subscription in a mobile network (maximum length of 7 digits)
* Operator Brand Name: a string (maximum 64 chars)
* Operator MMC/MNC: mobile country code and mobile network code (maximum 6 digits)
* Call type: one of:
	+ MOC: outgoing voice call
	+ MTC: incoming voice call
	+ SMS-MO: outgoing message
	+ SMS-MT: incoming message
	+ GPRS: internet
* Duration: in seconds
* Download: MB downloaded (if type is GPRS)
* Upload: MB uploaded (if type is GPRS)
* Third party MSISDN: corresponding third party in this call (empty for GPRS)
* Third party operator MMC/MNC: corresponding third party's mobile operator (in this call)

### Tech Stack
The project utilizes the following technologies:
* **Programming Languages:** C
* **Libraries:** None
* **Frameworks:** None

### Directory Structure
The project directory structure is as follows:
```markdown
.
├── .gitignore
├── README.md
├── bin
│   └── 1.txt
├── data
│   ├── customerbilling.txt
│   ├── cdrdata.txt
│   └── operatorbilling.txt
├── inc
│   └── cdrheader.h
├── make
│   └── 4.txt
├── obj
│   └── 5.text
├── src
│   ├── customerdataprocess.c
│   ├── customerdataprocess_test.c
│   ├── cdrheader.h
│   ├── demo_test.txt
│   ├── interoperatorbilling.c
│   ├── interoperatorbilling_test.c
│   ├── login.c
│   ├── login_main_test.c
│   ├── server.c
│   ├── client.c
│   └── cdrdata.txt
└── userdetails.txt
```

### Installation and Startup
To install and start the project, follow these steps:
1. Clone the repository using `git clone`
2. Navigate to the project directory using `cd`
3. Compile the source code using `gcc` (e.g., `gcc -o server server.c`)
4. Run the server using `./server`

### Usage/API Examples
The project provides the following API examples:
* **Customer Billing:** `customerdataprocess.c`
* **Inter Operator Settlement:** `interoperatorbilling.c`
* **Server:** `server.c`
* **Client:** `client.c`

### Contributing Guidelines
To contribute to the project, please follow these guidelines:
1. Fork the repository using `git fork`
2. Create a new branch using `git branch`
3. Make changes and commit using `git commit`
4. Push changes to the forked repository using `git push`
5. Create a pull request using `git pull-request`

### Licensing Information
The project is licensed under the [MIT License](https://opensource.org/licenses/MIT).