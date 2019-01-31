# HIRS ACA Getting Started Guide for Centos 7.4 or Newer

1. Setup the Attestation CA and Client (refers to the [Installation Notes](https://github.com/nsacyber/HIRS/wiki/installation_notes) page)
   1. [Install a HIRS Server](https://github.com/nsacyber/HIRS/wiki/installation_notes#installing-the-aca) 
   1. Enable your client device's TPM in its BIOS (typically defaults to disabled)
   1. [Install the HIRS provisioner](https://github.com/nsacyber/HIRS/wiki/installation_notes#installing-the-provisioner) on a TPM-enabled device
   1. [Install the PACCOR utility](https://github.com/nsacyber/HIRS/wiki/installation_notes#installing-paccor) on a TPM-enabled device.
   1. [Test the HIRS Client/Server setup](#test-the-hirs-client_server-setup)
1. Configure the Attestation CA to perform Endorsement Credential Validation
   1. Determine the TPM Manufacturer using the [ACA Portal](#using-the-aca-portal) or the [command line utilities](#using-the-command-line). 
   1. [Download the TPM Manufacturers trust chains](#download-tpm-trust-chains)
   1. [Upload TPM trusted certificates to the ACA](#upload-trusted-certificates-into-the-aca)
   1. [Test the EK Credential Validation](#test-ek-credential-validation)
1. Configure the Attestation CA to perform Platform Credential Validation
   1. [Generating Platform Certificate Test Patterns](#generating-platform-certificate-test-patterns)
   1. [Upload the Platform Credential and self-signed root test CA certificates into the ACA](#upload-platform-credentials-into-the-aca)
     1. [Test the Credential validation on the device with the TPM](#platform-credential-validation)

# Test the HIRS Client_Server setup

1.	Make sure to disable all Credential Validations on the Policy page of the ACA:
![ACA_Default_Policy](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Default_Policy.jpg)
 
2.	On the client, issue the following command in a terminal:<br>
`> sudo tpm_aca_provision`

3.	Select the Validation Reports tab to see the status of the request:![ACA_ValidationReport_Default_Policy]
![ACA_ValidationReport_Default_Policy](https://github.com/nsacyber/HIRS/blob/master/images/ACA_ValidationReport_Default_Policy.jpg) 
4.	The appearance of the green check box
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Result column indicates success. Note that there are no checks in the Endorsement, Platform, or Platform Attributes columns. The current policy setting did not require any credential validation.

# Obtain the device's TPM Manufacturer's Root and Intermediate CA certificates
In an operational environment, the TPM manufacturer should be determined by consulting system specifications issued by the vendor at purchase time. However for this proof-of-concept, it is acceptable to look up the manufacturer from the local device.
## Using the ACA Portal

Even though the Endorsement Credential was not required by the ACA during provisioning, it should have been delivered as part of the request. 

1.	To see the Endorsement Certificate, select the Endorsement Credentials page (also called the Endorsement Key Credentials page): 
![ACA_Endorsement_Credential](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Endorsement_Credential.jpg)
2.	To see the details of the Endorsement Credential, select the display icon ![DisplayIcon](https://github.com/nsacyber/HIRS/blob/master/images/DisplayIcon.jpg) for the credential obtained during the provisioning process. Read the issuer field to determine the manufacturer:
![ACA_Endorsement_Credential](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Endorsement_Credential.jpg)

## Using the Command Line

Identify the Client’s TPM manufacturer and obtain a copy of the TPM Manufacturers Trust Chain (one or more x.509 certificates used to validate Endorsement Credentials).

1. Determine if the device is a TPM 1.2 or TPM2.0 (should be listed of the devices spec sheet).<br>
```
> dmesg | grep -i tpm
```
Example output:
```
[    0.579288] tpm_tis 00:07: 1.2 TPM (device-id 0x0, rev-id 78
```
2. Copy the get_ek.sh script from the scripts folder of the HIRS projects
```
> sudo get_ek.sh | openssl x509 -inform der -noout  -issuer
```
Example output:```issuer= /C=CH/O=STMicroelectronics NV/CN=STM TPM EK Intermediate CA 02```

NOTE: <br> 
```O=``` refers to the TPM Manufacturer <br>
```CN=``` refers to the signer of the EK certificate which, in this case, is an intermediate CA (indicates at least one more CA cert is needed). <br>
```CA 02``` implies there is more than 1 CA, so select the correct certificates.

Now you are ready to download the TPM Manufactures Root and Intermediate Certificate Chains


# Download TPM Trust Chains

The best single source for TPM Manufacturer CA certificates is kept by Microsoft:
https://docs.microsoft.com/en-us/windows-server/virtualization/guarded-fabric-shielded-vm/guarded-fabric-install-trusted-tpm-root-certificates

Some TPM Manufacturers have TPM CA certificates available on the web (not a complete list):

Infineon: https://www.infineon.com/cms/en/product/promopages/optiga_tpm_certificates/#SLB9670xx2.0

ST Microelectronics: (Document which lists the URL for the certificates)
https://www.st.com/content/ccc/resource/technical/document/data_brief/fc/46/5e/73/66/bf/42/d4/DM00213539.pdf/files/DM00213539.pdf/jcr:content/translations/en.DM00213539.pdf

Once the certificates have been downloaded, they may need to be unzipped. Once they are available as individual files, proceed to upload the trusted certificate(s) to the ACA.

# Upload Trusted Certificates into the ACA

Navigate to the Trust Chain Management Page and click on the ![AddIcon](https://github.com/nsacyber/HIRS/blob/master/images/AddIcon.jpg) symbol next to "Import Trust Chain CA Certificate" to upload the certificates:

![ACA_Import_Trust_Chain_Cert](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Import_Trust_Chain_Cert.jpg)

You can load a single certificate or all the certificates provided by the manufacturer at this stage. Just note that while there could be dozens of manufacturer certificates, typically only a few are needed.

For the Endorsement Credential, the issuer certificate and the certificates of any of its subsequent issuers are needed. There may be several, depending upon the PKI configuration of the Manufacturer.

# Test EK Credential Validation
1.	Navigate to the Policy page and enable Endorsement Credential Validation by selecting the edit icon    
![EditIcon](https://github.com/nsacyber/HIRS/blob/master/images/EditIcon.jpg) next to the Endorsement Credential Validation label:
![ACA_EKValidate_Policy.](https://github.com/nsacyber/HIRS/blob/master/images/ACA_EKValidate_Policy.jpg)
2. On the client, issue the following command in a terminal:<br>
`> sudo tpm_aca_provision`
3. Check the success on the Validation reports page:
![ACA_ValidationReport_EK_Policy](https://github.com/nsacyber/HIRS/blob/master/images/ACA_ValidationReport_EK_Policy.jpg)
The appearance of the green check box
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Result column indicates success. The green check box 
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Endorsement column links back the Endorsement Credential obtained from the TPM during the provisioning process.

# Generating Platform Certificate Test Patterns

The HIRS Open Source release contains a Platform Certificate test generator (PACCOR) that can be used for generating Platform Credentials used for testing purposes. Follow the instructions for installing PACCOR before continuing. The PACCOR documentation contains instructions for configuring it for Platform Credential generation.

PACCOR currently supports the following fields as default components (although more can be added) within the Platform Credential:

* Baseboard (Motherboard)
* Processor
* Firmware (BIOS/UEFI)
* Chassis
* Memory
* Hard Drive/SSD
* NIC

## Create a Platform Credential and self signed test root CA Key Pair

PACCOR creates a self signed certificate that can be used as a Root CA certificate and a Platform Credential based on the component information from the current device. The Platform Credential that is produced is signed by the self-signed Root CA certificate. Together, these two certificates are referred to as "test patterns". To create a test pattern, run the PACCOR provided pc_testgen.sh script (as root).<br>

`> sudo sh /opt/paccor/scripts/pc_certgen.sh`

This script will create a folder in your home directory called pc_testgen that will contain a self-signed certificate named PCTestCA.example.com.pem, which is intended to be uploaded to the ACA as a trust chain. It will also contain a Platform Credential file with a named `platform_cert.crt`. This is intended to be uploaded into the ACA as a Platform Credential.

Test patterns will be placed in the /opt/paccor/scripts/pc_testgen directory. Permissions will need to be changed on the test patterns in order to use them in the following steps:

`> sudo chmod 744 /opt/paccor/scripts/pc_testgen/PCTestCA.example.com.pem`

`> sudo chmod 744 /opt/paccor/scripts/pc_testgen/platform_cert*.crt`
 
### Upload the Platform Manufacturer's CA Certificates
The platform Manufactures CA Certificate (or the test CA certificate created (in the above sequence) needs to be uploaded in the ACA trust store. Select the ![AddIcon](https://github.com/nsacyber/HIRS/blob/master/images/AddIcon.jpg)symbol:

![ACA_Import_Trust_Chain_Cert](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Import_Trust_Chain_Cert.jpg)
 
Then select the Platform CA certificate(s) to be uploaded.

### Upload Platform Credentials into the ACA

Upload the Platform Credentials to the ACA via the ACA's Platform Credential page. Select the add icon ![AddIcon](https://github.com/nsacyber/HIRS/blob/master/images/AddIcon.jpg) next to the Import Platform Credentials label:

![ACA_Import_Platform_Cred](https://github.com/nsacyber/HIRS/blob/master/images/ACA_Import_Platform_Cred.jpg)

### Set the ACA policy to process Platform Credentials
1.	Navigate to the Policy page and enable Platform Credential Validation by selecting the edit icon  ![EditIcon](https://github.com/nsacyber/HIRS/blob/master/images/EditIcon.jpg) next to the Platform Credential label. Then do the same for Platform Credential Attributes Validation.
![ACA_PCValidate_Policy](https://github.com/nsacyber/HIRS/blob/master/images/ACA_PCValidate_Policy.jpg)
# Platform Credential Validation

1.	On the client, issue the following command in a terminal:<br>
`> sudo tpm_aca_provision`
2.	Check the success on the Validation reports page:
![ACA_ValidationReport_PC_Policy](https://github.com/nsacyber/HIRS/blob/master/images/ACA_ValidationReport_PC_Policy.jpg)

The appearance of the green check box
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Result column indicates success. The green check box 
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Endorsement column links back the Endorsement Credential obtained from the TPM during the provisioning process. The green check box 
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Platform column links back the Platform Credential obtained during the previous create Platform Credential creation process. The green check box 
![GreenCheckIcon](https://github.com/nsacyber/HIRS/blob/master/images/GreenCheckIcon.jpg)
under the Platform Attributes column indicates a success in checking the Platform Credential component fields against values obtained from the client. Any failed component comparison will cause this field to change to a red icon  ![RedFailIcon](https://github.com/nsacyber/HIRS/blob/master/images/RedFailIcon.jpg)indicating a failure.