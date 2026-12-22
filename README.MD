# Integrating Microsoft Entra with Ellucian Banner Apps

**Author:** Tim Authement, Nicholls State University <br>
**Source:** [https://github.com/tauthement/banner-entra-sso-guide](https://github.com/tauthement/banner-entra-sso-guide)

## Table of Contents

* [Introduction](#introduction)
* [Microsoft Entra](#microsoft-entra)
	* [Creating an Entra Application](#creating-an-entra-application)
	* [Creating a Sign-In Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
* [Creating Keystores](#creating-keystores)
	* [Creating a Java Keystore for Service Provider Applications](#creating-a-java-keystore-for-service-provider-applications)
	* [Creating a PKCS #12 version of the Java Keystore](#creating-a-pkcs-12-version-of-the-java-keystore)
	* [Exporting the Service Provider Public Certificate](#exporting-the-service-provider-public-certificate)
* [Creating a Service Provider XML Metadata File](#creating-a-service-provider-xml-metadata-file)
* [Creating an Identity Provider XML Metadata File](#creating-an-identity-provider-xml-metadata-file)
	* [Banner 9 Self-Service Apps and Application Navigator IDP XML Metadata File](#banner-9-self-service-apps-and-application-navigator-idp-xml-metadata-file)
	* [Banner Admin Pages, Banner Access Management, and Banner 8 Self-Service IDP XML Metadata File](#banner-admin-pages-banner-access-management-and-banner-8-self-service-idp-xml-metadata-file)
* [Banner 9 Self-Service Apps and Application Navigator](#banner-9-self-service-apps-and-application-navigator)
    * [Task List for Banner 9 Self-Service Apps and Application Navigator](#task-list-for-banner-9-self-service-apps-and-application-navigator)
	* [Configuring Entra for Banner 9 Self-Service Apps and Application Navigator](#configuring-entra-for-banner-9-self-service-apps-and-application-navigator)
	* [Configuring Banner 9 Self-Service Apps and Application Navigator](#configuring-banner-9-self-service-apps-and-application-navigator)
		* [Java Keystore File for Banner 9 Self-Service Apps and Application Navigator](#java-keystore-file-for-banner-9-self-service-apps-and-application-navigator)
		* [Service Provider XML Metadata File for Banner 9 Self-Service Apps and Application Navigator](#service-provider-xml-metadata-file-for-banner-9-self-service-apps-and-application-navigator)
		* [Identity Provider XML Metadata File for Banner 9 Self-Service Apps and Application Navigator](#identity-provider-xml-metadata-file-for-banner-9-self-service-apps-and-application-navigator)
		* [Application Groovy File](#application-groovy-file)
    * [Configuring Session Timeouts for Banner 9 Self-Service Apps and Application Navigator](#configuring-session-timeouts-for-banner-9-self-service-apps-and-application-navigator)
    * [Configuring Browsers to Work With Application Navigator and Entra](#configuring-browsers-to-work-with-application-navigator-and-entra)
	    * [Whitelisting Application Navigator in Google Chrome](#whitelisting-application-navigator-in-google-chrome)
	    * [Whitelisting Application Navigator in Mozilla Firefox](#whitelisting-application-navigator-in-mozilla-firefox)
        * [Configuring macOS Safari for Application Navigator](#configuring-macos-safari-for-application-navigator)
* [Banner Admin Pages and Banner Access Management](#banner-admin-pages-and-banner-access-management)
    * [Task List for Admin Pages and Access Management](#task-list-for-admin-pages-and-access-management)
	* [Configuring Entra for Banner Admin Pages](#configuring-entra-for-banner-admin-pages)
	* [Configuring Entra for Banner Access Management](#configuring-entra-for-banner-access-management)
	* [Configuring Tomcat's Cookie Settings](#configuring-tomcats-cookie-settings)
	* [Configuring Banner Admin Pages and Banner Access Management](#configuring-banner-admin-pages-and-banner-access-management)
		* [Java Keystore File for Banner Admin Pages and Banner Access Management](#java-keystore-file-for-banner-admin-pages-and-banner-access-management)
		* [Service Provider XML Metadata File](#service-provider-xml-metadata-file-for-banner-admin-pages-and-banner-access-management)
		* [Identity Provider XML Metadata File](#identity-provider-xml-metadata-file-for-banner-admin-pages-and-banner-access-management)
		* [Deploying with ESM](#deploying-with-esm)
		* [Configuring the Admin Pages and Access Management Session Timeout](#configuring-the-admin-pages-and-access-management-session-timeout)
		* [Configuring the Admin Pages and Access Management SAML Token Lifetime](#configuring-the-admin-pages-and-access-management-saml-token-lifetime)
        * [Testing the Admin Pages' SSO Without Application Navigator](#testing-the-admin-pages-sso-without-application-navigator)
* [Banner 8 Self-Service](#banner-8-self-service)
    * [Task List for Banner 8 Self-Service](#task-list-for-banner-8-self-service)
	* [Configuring Entra for Banner 8 Self-Service](#configuring-entra-for-banner-8-self-service)
	* [Java Keystore File for Banner 8 Self-Service](#java-keystore-file-for-banner-8-self-service)
	* [Service Provider XML Metadata File for Banner 8 Self-Service](#service-provider-xml-metadata-file-for-banner-8-self-service)
	* [Identity Provider XML Metadata File for Banner 8 Self-Service](#identity-provider-xml-metadata-file-for-banner-8-self-service)
	* [Configuring SSOManager](#configuring-ssomanager)
    * [Configuring the Tomcat Session Timeout for SSB8](#configuring-the-tomcat-session-timeout-for-banner-8-self-service)
	* [Update GUACONF](#update-guaconf)
* [AppXtender (Banner Document Management)](#appxtender-banner-document-management)
    * [Task List for AppXtender](#task-list-for-appxtender)
	* [Configuring Entra for AppXtender](#configuring-entra-for-appxtender)
	* [PKCS #12 Keystore File](#pkcs-12-keystore-file)
	* [Configuring AppXtender](#configuring-appxtender)
	* [Configuring SSO Integration with Banner Admin Pages and AppXtender](#configuring-sso-integration-with-banner-admin-pages-and-appxtender)
* [AppEnhancer (Banner Document Management)](#appenhancer-banner-document-management)
    * [Task List for AppEnhancer](#task-list-for-appenhancer)
    * [Configuring Entra for AppEnhancer Web Access](#configuring-entra-for-appenhancer-web-access)
    * [Configuring Entra for AppEnhancer Admin](#configuring-entra-for-appenhancer-admin)
    * [Creating the AppEnhancer SSO Certificate](#creating-the-appenhancer-sso-certificate)
    * [Configuring AppEnhancer Web Access](#configuring-appenhancer-web-access)
    * [Configuring AppEnhancer Admin](#configuring-appenhancer-admin)
    * [Migrate Existing BDM SSO Users to AppEnhancer SSO](#migrate-existing-bdm-sso-users-to-appenhancer-sso)
    * [Configuring SSO Integration with Banner Admin Pages and AppEnhancer](#configure-sso-integration-with-banner-admin-pages-and-appenhancer)
    * [Direct Linking to AppEnhancer](#direct-linking-to-appenhancer)

## Introduction

The purpose of this documentation is to explain how to integrate Microsoft Entra as a single sign-on (SSO) provider with various Ellucian Banner apps. While Ellucian does have documentation pertaining to setting up SSO with different apps, those documents only cover Ethos Identity Management as the identity provider. I have done my best, through trial and error, to compile documentation to get several Banner applications working with Microsoft Entra and SAML. What works in my environment may not work in your environment. Modify your approach as needed. This documentation should only serve as a jump start on integrating Microsoft Entra with Banner apps.

Some key words in this document are service provider (SP) and identity provider (IDP). A service provider will be an application which provides a service to your users, such as Application Navigator, Student Self-Service, and Student Registration Self-Service. An identity provider is a service that provides authentication for your application, such as Microsoft Entra or Ethos Identity Management.

This documentation will cover manually configuring the applications and briefly discuss using ESM to deploy Banner Admin Pages and Banner Access Management. You should modify these methods to suit your deployment methods, or work with the person responsible for deploying your applications. The respective applications will have documentation in the Customer Center that discuss deployment. The Ellucian SSO Handbook is also a great resource for more information on implementing SAML with your applications. 

**DISCLAIMER:** This documentation is presented without warranty. I don't claim to be an expert in this subject matter, but I have been working with single sign-on for several years. I'm bound to get things wrong and will gladly admit when I am. These instructions mostly reflect my own institution's environment. You know your environment better than I do. Please modify these instructions to your own needs and let me know if you think anything should be corrected. 

## Microsoft Entra

Formerly called Microsoft Azure Active Directory (Azure AD), Microsoft Entra is a cloud-based identity and access management service that provides single sign-on (SSO) capabilities for organizations. MS Entra supports two SSO protocols, OpenID Connect and SAML 2.0. This guide will be using SAML 2.0 since Ellucian supports SAML and CAS on most of their apps. CAS is not supported by MS Entra.

### Creating an Entra Application

1. Login to the Microsoft Entra Admin Center
2. Go to `Application` > `Enterprise Applications` in the menu
3. Click on `New Application`
4. On the Browse Microsoft Entra Gallery page, click on `Create your own application`
5. In the popup, enter a name for your application.
6. In the `What are you looking to do with your application?` section, choose `Integrate any other application you don't find in the gallery (Non-gallery)`. This will allow you to create an application capable of using SAML.
7. Click Create.
8. Add users and groups allowed to authenticate:
	1. Within the Enterprise Application menu, click on `Users and groups`.
	2. Click `Add user/group`.
	3. On the `Add Assignment` page, click on `None selected` under `Users and groups`.
	4. Add any user and/or groups that are allowed to login to the Entra application. If users are not specified individually or in a specified group, the user will receive a message about the application being blocked after logging in. 
		* Please note that Entra does not recursively look at nested group membership. Suppose Group 1 is added to the “Users and groups” page and a user is in Group 2. If Group 2 is a nested member of Group 1, Entra will not traverse nested group memberships. Group 2 will need to be added to the `Users and groups` page as well.
	5. Click `Assign`.
9. In the enterprise application menu, click on `Single sign-on`.
10. Click on the SAML box
11. On the “Set up Single Sign-On with SAML” page, you will see five boxes labeled with numbers. The steps below will detail each one.
	* **Box 1 - Basic SAML Configuration**
		* Click Edit at the top right of the first box labeled `Basic SAML Configuration`. Enter a unique name in the “Identifier (Entity ID)” field. This name will be used in your service provider XML metadata file later on and should be unique to each Banner application and unique to your Entra tenant. 
			* Ex. `banner-stuss-test-sp`
		* Enter the ACS (Assertion Consumer Service) URL of your Banner app in the `Reply URL` field. 
			* Below is just an example. Each Banner app section will include more specific examples. Please check the respective section instead of copying this one. Replace `entity-id` with the Entity ID entered in the “Identifier” field.
			* **NOTE:** Do not add `/alias/*entity-id*` to the ACS URL for Banner Admin Pages, Banner Access Management, and SSOManager (Banner 8 Self-Service).
            * Application Navigator and Self-Service 9 applications:
                * Ex. `https://server.univ.edu:8443/StudentSelfService/saml/SSO/alias/*entity-id*`
            * Banner Admin Pages and Banner Access Management:
                * Ex. `https://server.univ.edu:8443/BannerAdmin.ws/saml/SSO`
			* The URL is case-sensitive.
			* Modify the URL and port to point to your server.
		* Enter a URL in the `Logout URL` field. This URL will be used to send data to the app in the event of a Single Logout (SLO) being triggered. If you don't use SLO, you may ignore this field. The URL will follow the example below. Replace `entity-id` with the Entity ID entered in the “Identifier” field. Below is just an example. Each Banner app section will include more specific examples.
			* Ex. `https://server.univ.edu:8443/StudentSelfService/saml/SingleLogout/alias/*entity-id*`
			* **NOTE:** Do not add `/alias/*entity-id*` to the Logout URL for Banner Admin Pages, Banner Access Management, and SSOManager (Banner 8 Self-Service).
				* Ex. `https://server.univ.edu:8443/BannerAdmin.ws/saml/SingleLogout`
		* Click Save
	* **Box 2 - Attributes & Claims**
		* Click Edit at the top right of the `Attributes & Claims` box.
		* You can leave the `Unique User Identifier (Name ID)` claim alone unless an app requires it. None of the apps in this guide use it.
		* Delete all of the default claims under `Additional Claims`. None of these will be used in the app.
		* Click `Add new claim` at the top of the page. 
		* Enter `UDC_IDENTIFIER` in the Name field. It must be in all caps. 
			* This is the default attribute shipped by Ellucian for all apps. The name can be changed in the respective SSB app's groovy file under the “authenticationAssertionAttribute” setting. You will need this value synced to your Entra tenant. If you're unsure if the value is synced, contact your Entra administrators. This value will be used to identify the user in the Banner DB. 
		* Leave `Namespace` empty.
		* Select `Attribute` for “Source”.
		* For `Source Attribute`, select the attribute which your UDCID is being synced to.
		* Leave the `Claim Conditions` and `Advanced SAML claims options` sections alone.
		* Click Save.
	* **Box 3 - SAML Certificates**
		* Click the `Download` link next to `Federation Metadata XML`.
			* Save and rename this file to be relevant to the app you will be deploying. This will be the identity provider XML metadata file for some of the apps. Each app will have its own identity provider XML metadata file. 
		* Click the `Download` link next to `Certificate (Base64)`.
			* This will be referred to as your identity provider certificate. Each Entra app will have its own identity provider certificate. If you downloaded the identity provider XML metadata file, you don't need to download the certificate since it's already included in the XML file. However, if you want to manually create your own identity provider XML metadata files, you will need to download the identity provider certificate. 
            * To keep track of things, I recommend renaming the file similar to your entity ID.
                * Ex. `banner-stuss-test-idp.cer`
		* For `Signing Option`, select `Sign SAML Assertion`.
		* For `Signing Algorithm`, select `SHA-256`. 
		* Under `Notification Email Addresses`, add any email addresses that should be alerted when the certificate is about to expire. You will need to update the certificate in the identity provider XML metadata file when it expires.
	* **Box 4 - Set up "Entra App Name"**
		* There's nothing to configure here. The URLs listed here will be used later on in the app configuration files. You may want to document them, or come back to them later.
	* **Box 5 - Test Single Sign-on with "Entra App Name"**
		* Ignore this step for now. If the Banner app is not configured yet, this test will not work. You can use this after the Banner app is setup.

### Creating a Sign-In Frequency Conditional Access Policy

A Conditional Access policy will need to be configured for the sign-in frequency in Banner apps to avoid getting errors such as “Invalid username/password” or “Session Initialization Failed”. When you configure your AppNav, Banner Admin Pages, and Banner Self-Service apps, you should set the variable called `maxAuthenticationAge` (in seconds) to match the timeout period you set here. For example, 12 hours = 43200 seconds. Set `maxAuthenticationAge` to the same value as the timeout period set in Entra. If it is lower, Entra may send a sign-in that the application considers too old, which causes the aforementioned errors. The current default session period for Entra is 90 days. Although Entra allows a sign-in frequency as low as one hour, use a value greater than one hour because Ellucian recommends that the application's SAML token lifetime be greater than Entra's, which is 1 hour by default. For the sake of this documentation, I will use a 12-hour sign-in frequency. By setting it to 12 hours, users should only have to login once a work day on a device and not be overburdened with multi-factor authentication. 

Please note that this value will be separate from the Tomcat session timeout period and the Banner application session timeout period. The SAML token lifetime and application session timeout period are different and ideally, the SAML token lifetime should last longer than the application session timeout period. By having a longer SAML token lifetime, the application session can expire and free up memory on the server. When a user needs to access the application after the session timeout cookie expires but while the SAML token is still valid, the user will be automatically logged in using SSO.

Please refer to Microsoft's documentation on how to [configure adaptive session lifetime policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-session-lifetime). You should only need to set up Policy 1 (Sign-in Frequency Control). Policy 2 and 3 are optional. 

You will need to add new Entra applications to the conditional access policy each time an application is created. If you have multiple applications to create, I suggest creating the Entra applications first then adding multiple applications to the policy all at once to save time.

## Creating Keystores

A Java keystore is needed to generate a self-signed certificate for the service provider applications (Admin Pages, Self-Service apps, Banner 8 Self-Service, etc.). The commands used in this documentation are for the Linux/macOS version of keytool. However, the Windows version of keytool should be very similar. Since the arguments available in keytool can vary depending on the version installed, it is recommended to look up the documentation for that version.

The Java keystore should be stored somewhere on your server that is readable by the Linux user running your Tomcat server. The command below will generate a self-signed certificate that is valid for 9999 days. Please modify the validity period to your liking. To ensure compatibility with Entra, the keystore must use SHA256 with RSA as the signing algorithm. For compatibility with Banner apps, the keystore type must be in JKS format. In my testing, the Banner apps do not support PKCS12 keystores for the SAML configuration.

Once the keystore is created, the X.509 public certificate will need to be exported. Keep the file stored away to be used within the service provider XML metadata file later. The same keystore file (and exported public certificate) can be used for all of the applications. You do not need to create a keystore for each application. 

It is also recommended to create a keystore for each environment (DEV, TEST, PROD) just to keep things separate, but not required. Do what is best for your work environment. This documentation will be based around the TEST environment.

### Creating a Java Keystore for Service Provider Applications

This file will only be used for the applications. You do not need to import this certificate into Entra.

1. Open a command line/terminal.
2. Navigate to a directory to store the Java keystore.
3. Run the following command:
	
	```
	keytool -genkey -keyalg RSA -alias banner-saml-sp \
			-keystore samlkeystore.jks -validity 9999 \
			-keysize 2048 -storetype JKS -sigalg SHA256withRSA
	```
4. Store the Java keystore on your server in a directory that is readable by the operating system user that runs the Tomcat application.
	* For this documentation, the `/u01/app/tomcat/saml` directory will be used and `tomcat` is the user that runs the Tomcat application.
5. Safely store the passwords used for the keystore and signing key. You will need these later when you configure SAML for the applications.

### Creating a PKCS #12 version of the Java Keystore

This version of the self-signed certificate will be used for Banner AppXtender. If you do not use AppXtender, feel free to ignore this step.

1. Convert the JKS file to a PFX file using the following command:

	```
	keytool -importkeystore -srckeystore samlkeystore.jks \
	 		-srcstoretype JKS -deststoretype PKCS12 \
			-destkeystore samlkeystore.pfx
	```
2. You will need to enter the destination and source keystore passwords. This keystore and password will only be used in the AppXtender configuration file.

### Exporting the Service Provider Public Certificate

This is a two-step process. You will first need to export the public certificate of the signing key from the Java keystore. Then you will need to convert the public certificate to Base64-encoded (PEM) format. 

1. Export the public certificate using the following command:
	
	```
	keytool -export -alias banner-saml-sp \
		-keystore samlkeystore.jks -file banner-saml-sp.pem
	```
2. A file named `banner-saml-sp.pem` will be created. Despite the `.pem` extension, this file is in binary DER format.
3. Convert the file to Base64-encoded (PEM) format using the following command:
	
	```
	keytool -printcert -rfc -file banner-saml-sp.pem > banner-saml-sp.crt
	````
4. A file named `banner-saml-sp.crt` will be created.
5. This will be used as your service provider certificate in your service provider XML metadata file.

## Creating a Service Provider XML Metadata File

1. Download the [sample service provider XML metadata file](/examples/banner-saml-sp.xml) from this project's [examples](/examples/) directory.
2. To edit this file, you will need the entity ID from “Box 1 - Basic SAML Configuration” of the Entra application setup. You will also need the service provider public certificate that was exported in the [Exporting the Service Provider Public Certificate](#exporting-the-service-provider-public-certificate) section.
3. Edit the following elements in the XML file:
    * `<md:EntityDescriptor>`
        * Set the `ID` and `entityID` attribute to be the same entity ID used in the Entra application setup (box 1 of the SAML setup).
    * `<ds:X509Certificate>`
        * In both `<ds:X509Certificate>` elements, add the X.509 certificate which you exported from the Java keystore. 
        * It should **not** contain the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines. You only need the Base64 encoded part of the file.
    * `<md:SingleLogoutService>`
        * In both `<md:SingleLogoutService>` elements, edit the `Location` attributes to the same URL. Use the following example and modify it for the application you are configuring. Replace `entity-id` with the app's entity ID.
        * Ex. `https://server.univ.edu:8443/StudentSelfService/saml/SingleLogout/alias/*entity-id*`
        * **NOTE:** Do not add `/alias/*entity-id*` to the URL for Banner Admin Pages, Banner Access Management, and SSOManager (Banner 8 Self-Service).
            * Ex. `https://server.univ.edu:8443/BannerAdmin.ws/saml/SingleLogout`
        * The URL is case-sensitive.
        * Modify the URL and port to point to your server.
    * `<md:AssertionConsumerService>`
        * In both `<md:AssertionConsumerService>` elements, edit the `Location` attributes to the same URL. Use the following example and modify it for the application you are configuring.
        * **NOTE:** Do not add `/alias/*entity-id*` to the ACS URL for Banner Admin Pages, Banner Access Management, and SSOManager (Banner 8 Self-Service).
        * Application Navigator and Self-Service 9 applications:
            * Ex. `https://server.univ.edu:8443/StudentSelfService/saml/SSO/alias/*entity-id*`
        * Banner Admin Pages and Banner Access Management:
            * Ex. `https://server.univ.edu:8443/BannerAdmin.ws/saml/SSO`
        * The URL is case-sensitive.
        * Modify the URL and port to point to your server.
4. Save the file.
5. Banner 9 Self-Service and Application Navigator only:
    * Store the XML file in a directory on your server that is readable by your Tomcat server. 
    * Ex. `/u01/app/tomcat/saml`
    * Other apps like Banner Admin Pages, Banner Access Management, and SSOManager (Banner 8 Self-Service), will require the metadata files to be added to the WAR files.

## Creating an Identity Provider XML Metadata File

Some apps discussed in this guide allow you to use the "Federation Metadata XML” file downloaded from Entra. For those apps that cannot use the downloaded file, you must manually create an identity provider metadata file.

### Banner 9 Self-Service Apps and Application Navigator IDP XML Metadata File

In my testing, these apps support using the "Federation Metadata XML" file that can be downloaded from the MS Entra SAML configuration page. 

1. Go to the Entra SAML configuration page.
2. In the “SAML Certificates” section, click Download next to "Federation Metadata XML”.
3. Rename the downloaded file to a name of your choosing. Preferably one without spaces so you don't have to escape any of the spaces later.
    * Ex. `banner-stuss-test-idp.xml`
4. Store the file to a location on your server that is readable by your Tomcat server. This file location will be used in the SSB App Groovy File section.
    * Ex. `/u01/app/tomcat/saml`

### Banner Admin Pages, Banner Access Management, and Banner 8 Self-Service IDP XML Metadata File

1. Download the [sample identity provider XML metadata file](/examples/banner-saml-idp.xml) from this project's [examples](/examples/) directory.
2. To edit this file, you will need the identity provider PEM certificate that was downloaded during the “Box 3 - SAML Certificates” section of the Entra application setup. You will also need the URLs from “Box 4 - Set up *Entra App Name*”.
3. Edit the following elements in the XML file.
    * `<md:EntityDescriptor>`
        * Change the “entityID” attribute to match the “Microsoft Entra Identifier” from the Entra SAML setup in “Box 4 - Set up *Entra App Name*”. This URL will start with sts.windows.net and include your Entra tenant ID.
        * Ex. `https://sts.windows.net/*entra-tenant-id*/`
    * `<ds:X509Certificate>`
        * Within the two `<ds:X509Certificate>` tags, insert the identity provider public certificate that was downloaded in `Box 3 - SAML Certificates` of [Creating an Entra Application](#creating-an-entra-application).
        * It should **not** contain the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines. You only need the Base64 encoded part of the file.
    * `<md:SingleLogoutService>`
        * In both `<md:SingleLogoutService>` elements, edit the `Location` attributes to the same URL. Copy the URL from the “Logout URL” field found in the Entra SAML configuration under “Box 4 - Set up *Entra App Name*”.
    * `<md:SingleSignOnService>`
        * In both `<md:SingleSignOnService>` elements, edit the `Location` attributes to the same URL. Copy the URL from the “Login URL” field found in the Entra SAML configuration under “Box 4 - Set up *Entra App Name*”.
4. Save the file and store it to a location on your server that is readable by your Tomcat server. This file location will be used in the SSB App Groovy File section.
    * Ex. `/u01/app/tomcat/saml`

## Banner 9 Self-Service Apps and Application Navigator

A sample Student Self-Service groovy file is available in the `examples` directory, but do not use the sample file with an application. It is only for demonstration purposes. The configuration files can change between releases and each app has different configurations. However, the SAML configuration should be fairly similar in all of the apps. You must modify the groovy file delivered with the version of the app being deployed.

The following Banner 9 Self-Service apps have been tested with these instructions: Communication Management, Employee SSB, Extensibility, Faculty SSB, Finance SSB, General SSB, Student Registration SSB, and Student SSB. Application Navigator is not a SSB app, but it is built on the same framework as the SSB 9 apps so it uses a similar configuration.

### Task List for Banner 9 Self-Service Apps and Application Navigator

- [ ] [Create an app in Entra](#creating-an-entra-application)
    - [ ] [Configuring Entra application for Banner 9 SSB and Application Navigator](#configuring-entra-for-banner-9-self-service-apps-and-application-navigator)
- [ ] [Configure a Sign-in Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
- [ ] [Locate or create a Java Keystore](#java-keystore-file-for-banner-9-self-service-apps-and-application-navigator)
- [ ] [Create a Service Provider XML File](#service-provider-xml-metadata-file-for-banner-9-self-service-apps-and-application-navigator)
- [ ] [Create an Identity Provider XML File](#identity-provider-xml-metadata-file-for-banner-9-self-service-apps-and-application-navigator)
- [ ] [Configure the App's Groovy File](#application-groovy-file)
- [ ] [Configure the App's Session Timeout](#configuring-session-timeouts-for-banner-9-self-service-apps-and-application-navigator)
- [ ] [Configure Tomcat's Cookie Settings](#configuring-tomcats-cookie-settings) (only for apps loaded within Application Navigator)
- [ ] [Whitelist Application Navigator in Google Chrome](#whitelisting-application-navigator-in-google-chrome)
- [ ] [Whitelist Application Navigator in Mozilla Firefox](#whitelisting-application-navigator-in-mozilla-firefox)
- [ ] [Configure macOS Safari for Application Navigator](#configuring-macos-safari-for-application-navigator)

### Configuring Entra for Banner 9 Self-Service Apps and Application Navigator

Use the following settings for creating an app in Entra:

* Entity ID = `banner-stuss-test-sp`
    * This can be whatever you want. Just make it unique to your Entra tenant. 
    * I will be using Banner 9 Student Self-Service as an example.
    * As of the [June 2026 releases](https://elluciansupport.service-now.com/customer_center?sys_kb_id=28f16ff197cf83108a76b6e8c253af21&id=kb_article_view), the entity ID needs to be [less than 30 characters](https://elluciansupport.service-now.com/customer_center?id=community_question&sys_id=7c9cc982976d4b90ebc2bdcfe153af8c). If you have to update the entity ID for this adjustment, make sure you update the entity ID in Entra, your Service Provider XML file, and in your application's .groovy file. 
* Reply URL (ACS URL) = `https://server.univ.edu:8443/StudentSelfService/saml/SSO/alias/banner-stuss-test-sp`
    * The URL is case-sensitive. Make sure “SSO” is capitalized. 
    * Modify the URL and port to point to your server.
    * As of the [June 2026 releases](https://elluciansupport.service-now.com/customer_center?sys_kb_id=28f16ff197cf83108a76b6e8c253af21&id=kb_article_view), you need to include "/alias/banner-stuss-test-sp" at the end of the ACS URL. Make sure to replace "banner-stuss-test-sp" with the app's entity ID.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Logout URL = `https://server.univ.edu:8443/StudentSelfService/saml/SingleLogout/alias/banner-stuss-test-sp`
    * Make sure to edit the entity ID at the end of the URL.
    * This URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Include the following attribute:
    * `UDC_IDENTIFIER`

### Configuring Banner 9 Self-Service Apps and Application Navigator

#### Java Keystore File for Banner 9 Self-Service Apps and Application Navigator

Please refer to the [Creating Keystores](#creating-keystores) section to learn how to create a keystore. The same keystore can be used for all of the apps in this guide. Place the Java keystore file in a location on the app server that is readable by Tomcat. For instance, I stored mine in `/u01/app/tomcat/saml` along with my XML metadata files. The directory is owned by the `tomcat` user and group.

#### Service Provider XML Metadata File for Banner 9 Self-Service Apps and Application Navigator

Copy the service provider XML metadata file found in the `examples` directory of this project. Modify it according to the [Creating a Service Provider XML Metadata File](#creating-a-service-provider-xml-metadata-file) instructions in this guide. 

The file will need to be stored on the same server as your application and be readable by Tomcat. For example, I stored the file at `/u01/app/tomcat/saml` and made the `tomcat` user and group the owner of the directory and the files within it. I store the identity provider XML metadata and Java keystore files in there as well.

#### Identity Provider XML Metadata File for Banner 9 Self-Service Apps and Application Navigator

For the Banner 9 Self-Service apps and Application Navigator, I had luck with using the "Federation Metadata XML" file downloaded from Entra. Please see the [Banner 9 Self-Service Apps and Application Navigator IDP XML Metadata File](#banner-9-self-service-apps-and-application-navigator-idp-xml-metadata-file) section of [Creating an Identity Provider XML Metadata File](#creating-an-identity-provider-xml-metadata-file) for more instructions. If those files don't work for you, please try manually creating the identity provider XML metadata file using the sample file in the `examples` directory of this project.

This file should be stored in the same location as the service provider XML metadata file and Java keystore.

#### Application Groovy File
    
Each of these apps is configured using a .groovy file. If you've ever deployed a SSB 9 app, you should be familiar with these. A [sample file](/examples/StudentSelfService_configuration.groovy) based on Student Self-Service's config file can be found in the [examples](/examples/) directory of this project.

The following settings will be broken down by the sections within the .groovy file.

##### Authentication Provider Configuration 

* `ssoEnabled`
    * Set to `true` to enable single sign-on for the application.
    * `boolean ssoEnabled = true`
* `authenticationProvider`
    * Set it to `saml` to use SAML as the SSO protocol.
    * **NOTE:** Use single quotes.
    * `authenticationProvider = 'saml'`
* `authenticationAssertionAttribute`
    * Set to `UDC_IDENTIFIER`.
    * `authenticationAssertionAttribute = 'UDC_IDENTIFIER'`

##### CAS Configuration

This will make sure that CAS is disabled. It is important to only have one single sign-on method enabled at a time.

* `active`
    * Set to `false`.
    * Since SAML will be used, make sure CAS is disabled. Double check this setting if you were previously using CAS.
    * Ex. `active = false`	

##### SAML Configuration

* `grails.plugin.springsecurity.saml.active`
    * Set this to `true` to enable SAML for the app.
    * Ex. `grails.plugin.springsecurity.saml.active = true`
* `banner.sso.authentication.saml.localLogout`
    * If you do not wish for the app to participate in Single Logout, set this to true.
    * This value needs to be in quotes despite being a boolean.
    * Ex. `banner.sso.authentication.saml.localLogout = 'false'`
* `grails.plugin.springsecurity.saml.keyManager.storeFile`
    * Set to the file location where the Java keystore is stored on the server. 	
    * This will need to be prepended with `file:`.
    * Ex. `grails.plugin.springsecurity.saml.keyManager.storeFile = 'file:/u01/app/tomcat/saml/samlkeystore.jks'`
* `grails.plugin.springsecurity.saml.keyManager.storePass`
    * Set to the password used for the keystore. This may not be the same password as the signing key password for the signing key within the keystore. 	
    * Refer to the passwords you stored when you created the keystore.
    * Ex. `grails.plugin.springsecurity.saml.keyManager.storePass = 'keystore-password'`
* `grails.plugin.springsecurity.saml.keyManager.passwords`
    * Use an associative array with the alias of the certificate within the Java keystore as the key and the certificate's signing key password as the value.
    * Ex. `grails.plugin.springsecurity.saml.keyManager.passwords = ['certificate-alias':'signing-key-password']`
* `grails.plugin.springsecurity.saml.keyManager.defaultKey`
    * Set to the `certificate-alias` from the previous step.
    * Ex. `grails.plugin.springsecurity.saml.keyManager.defaultKey = 'certificate-alias'`
* `grails.plugin.springsecurity.saml.maxAuthenticationAge`
    * This value sets the SAML token lifetime of the application. Set this value to be equal to the [Sign-In Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy). 
        * Entra's [default SAML token lifetime](https://learn.microsoft.com/en-us/entra/identity-platform/configurable-token-lifetimes#token-lifetime-policies-for-access-saml-and-id-tokens) is 1 hour. This is separate from the application's SAML token lifetime, which you are configuring here.
        * According to [this Ellucian guide](https://elluciansupport.service-now.com/customer_center?sys_kb_id=b85a1214c34d56986f99f8da050131e0&id=kb_article_view), "the SAML token lifetime setting for Banner applications should be greater than the IdP (Identity Provider) SAML token lifetime setting." Since Entra's default is 1 hour, set both `maxAuthenticationAge` and the sign-in frequency policy to the same value, greater than 1 hour.
    * A few examples: 3600 seconds = 1 hour, 14400 seconds = 4 hours, 43200 seconds = 12 hours
    * Ex. `grails.plugin.springsecurity.saml.maxAuthenticationAge = 43200`
* `grails.plugin.springsecurity.saml.metadata.sp.file`
    * Set to the file location, on the server, of your service provider XML metadata file created earlier. 
    * **NOTE:** You **do not** need to prepend it with `file:`.
    * Ex. `grails.plugin.springsecurity.saml.metadata.sp.file = "/u01/app/tomcat/saml/banner-stuss-test-sp.xml"`
* `grails.plugin.springsecurity.saml.metadata.providers`
    * Set to the file location, on the server, of your identity provider XML metadata file created earlier.
    * This is an associative array. The key should be `eis` and the value set to the file location.
    * Ex. `grails.plugin.springsecurity.saml.metadata.providers = [eis:'/u01/app/tomcat/saml/banner-entra-idp.xml']`
* `grails.plugin.springsecurity.saml.metadata.defaultIdp`
    * Set this to the entity ID of the identity provider (Entra). 
    * This URL can be found in the “Set up *Entra App Name*” box of the Entra SAML setup as the `Microsoft Entra Identifier`. The URL will start with `https://sts.windows.net` and include your Entra tenant ID.
    * Ex. `grails.plugin.springsecurity.saml.metadata.defaultIdp = "https://sts.windows.net/*entra-tenant-id*/"`
* `grails.plugin.springsecurity.saml.metadata.sp.defaults`
    * This is an associative array of settings for the service provider.
    * `local`
        * Set to `true`. No quotes are needed for booleans.
        * Ex. `local: true`
    * `alias`
        * Set to the entity ID of your SSB application. 
        * This is the value of `Identifier (Entity ID)` in the `Basic SAML Configuration` section of the Entra SAML configuration setup in [Creating an Entra Application](#creating-an-entra-application). It is also referenced in the service provider XML metadata file.
        * Ex. `alias: 'banner-stuss-test-sp'`
    * `securityProfile`
        * Set to `metaiop`.
        * Ex. `securityProfile: 'metaiop'`
    * `signingKey`
        * Set to the alias of the certificate within the [Java keystore](#creating-a-java-keystore-for-service-provider-applications).
        * Ex. `signingKey: 'certificate-alias'`
    * `encryptionKey`
        * Set to the alias of the certificate within the [Java keystore](#creating-a-java-keystore-for-service-provider-applications).
        * Ex. `encryptionKey: 'certificate-alias'`
    * `tlsKey`
        * Set to the alias of the certificate within the [Java keystore](#creating-a-java-keystore-for-service-provider-applications).
        * Ex. `tlsKey: 'certificate-alias'`
    * `requireArtifactResolveSigned`
        * Set to `false`.
        * Ex. `requireArtifactResolveSigned: false`
    * `requireLogoutRequestSigned`
        * Set to `false`.
        * Ex. `requireLogoutRequestSigned: false`
    * `requireLogoutResponseSigned`
        * Set to `false`.
        * Ex. `requireLogoutResponseSigned: false`
* Save the file and redeploy using your preferred deployment method.

### Configuring Session Timeouts for Banner 9 Self-Service Apps and Application Navigator

Application Navigator and Banner 9 Self-Service each have their own session timeout settings. Sessions are stored in Tomcat's memory and once a user's session has been inactive for the configured period, it is freed from Tomcat's memory. This may result in the user needing to reauthenticate. If the user's SAML token for the application is still valid, the application should go through the SSO flow without the user needing to reauthenticate with their credentials. 

For example, if you set the session timeout to be 4 hours and the SAML token is valid for 12 hours, a user could access the site again after 5 hours of inactivity and login without needing to reauthenticate. Tomcat will just create a new session. However, if the SAML token and the Tomcat session have both expired, the user will be prompted to reauthenticate with their credentials.

This setting is often configured using the `web.xml` file found in Tomcat's `conf` directory. However, if an application includes a `web.xml` with its `WEB-INF` directory, it will override Tomcat's `web.xml` settings. In this instance, Application Navigator and Banner 9 Self-Service override the setting on the application side through a setting in GUACONF.

**NOTE:** The SAML token lifetime is configured using the `grails.plugin.springsecurity.saml.maxAuthenticationAge` setting in the application's groovy file. The SAML token lifetime is not the same setting as the Tomcat session timeout. You must configure both. 

#### Configuring Session Timeouts for Banner 9 Self-Service Apps

1. Login to Banner Admin Pages.
2. Open `GUACONF`.
3. Select the Application ID of the Banner 9 Self-Service you are configuring.
    
    ex. `SSS` for Student Self-Service
4. Click `OK`.
5. On the Configurations tab, set the `defaultWebSessionTimeout` value to an integer in the amount of seconds.
    
    ex. `14400` (4 hours)
6. Click `Save`.

#### Configuring the Session Timeout for Application Navigator

1. Login to Banner Admin Pages
2. Open `GUACONF`
3. Select `AppNav` as the Application ID
4. Click OK.
5. On the Configurations tab, set the `seamless.sessionTimeout` value to an integer in the amount of minutes.
    
    ex. `240` (4 hours)
6. Click `Save`.

### Configuring Browsers to Work With Application Navigator and Entra

Due to Application Navigator and Admin Pages needing to store a third-party cookie from Entra, some of the major browsers need to be configured to allow third-party cookies. Google Chrome, Mozilla Firefox, and macOS Safari are the only browsers I have encountered having issues at the time of this writing (Feb 5, 2025). Microsoft Edge worked without any needs for configuration changes in my testing. This is subject to change.

#### Whitelisting Application Navigator in Google Chrome

Google Chrome now blocks third-party cookies by default to limit cross-site tracking. A third-party cookie is any cookie that does not belong to a server using the same domain as your Application Navigator server. For instance, a cookie from server2.univ.edu would be a first-party cookie if your Application Navigator server is appnav-test.univ.edu since it uses the same domain (univ.edu). A cookie from login.microsoftonline.com does not use the univ.edu domain, so it would be considered a third-party cookie. 

When you load a form in Application Navigator, App Nav attempts to load Admin Pages in an inline frame, which contacts login.microsoftonline.com to verify that the user is logged in to Entra. When Entra tries to store a third-party cookie from login.microsoftonline.com, Application Navigator will not finish loading the Admin Pages form due to Chrome blocking third-party cookies. This usually results in an error that states "Authentication Failed / Problem in external authentication service" or "Service Invocation Failed".

To fix this, we must set Google Chrome to allow Application Navigator to load third-party cookies.

* Open Chrome's settings.
* Go to `Privacy and security`.
* Click `Third-party cookies`.
* Scroll to the `Sites allowed to use third-party cookies` section.
* Click the `Add` button.
* Add the URI of the Application Navigator server:
    * Example: `appnav-test.univ.edu`
    * NOTE: You may also whitelist your entire domain by using the following format: `[*.]univ.edu`.
* Click `Add`.
* Reload Application Navigator and try to load a form.

If your institution uses an MDM to manage computers, Google Chrome can be mass-configured to whitelist Application Navigator using the [BlockThirdPartyCookies](https://chromeenterprise.google/policies/block-third-party-cookies/) and [CookiesAllowedForUrls](https://chromeenterprise.google/policies/cookies-allowed-for-urls/) settings. The `BlockThirdPartyCookies` setting must be set to `true` for `CookiesAllowedForUrls` to work. Please speak to your MDM administrator about deploying the exception list.

Additional information can be found at the following site: [Allow or restrict third-party cookies](https://support.google.com/chrome/a/answer/14439269).

#### Whitelisting Application Navigator in Mozilla Firefox

Just like Google Chrome, Mozilla has decided to start blocking third-party cookies in Firefox. Firefox's Enhanced Tracking Protection default setting of "Standard" doesn't allow for Admin Pages to load because of the cookie setting as well as Entra sending the `X-Frame-Options=deny` header in the response. We can get around this by whitelisting Application Navigator's URL in Firefox's Enhanced Tracking Protection settings.

* Open Firefox's settings.
* Go to `Privacy & Security`.
* Under the `Enhanced Tracking Protection` section, click `Manage Exceptions...`.
* In the `Address of website` field, enter the base URL of your Application Navigator server.
    * Example: `https://appnav-test.univ.edu:8443`
    * Add all instances of Application Navigator that your institution uses (ie. TEST, PROD).
* Click `Add Exception`.
* Click `Save Changes`.
* Reload Application Navigator and try to load a form. 

If your institution uses an MDM to manage computers, Firefox can be mass-configured to whitelist Application Navigator using the [EnableTrackingProtection](https://mozilla.github.io/policy-templates/#enabletrackingprotection) setting. Please speak to your MDM administrator about deploying the exception list.

#### Configuring macOS Safari for Application Navigator

Unfortunately, macOS's Safari does not allow you to whitelist just one site. The setting to allow Application Navigator and Admin Pages to work with Entra is all or nothing. You must disable cross-site tracking prevention completely.

* Open macOS Safari's settings.
* Go to the `Privacy` tab.
* Uncheck `Prevent cross-site tracking`

## Banner Admin Pages and Banner Access Management

Banner Admin Pages and Banner Access Management both follow very similar procedures with only slight variations. Unlike the Application Navigator and Self-Service apps, you will not be editing an app's .groovy file. These two apps are commonly deployed and configured through ESM. If you use ESM, I recommend checking out the Single Sign-On Handbook for more information. I previously had information regarding the manual configuration of these apps to use SAML, but I wasn't confident in the information shared so it was removed. While it should be possible to manually configure the applications, I recommend using ESM. 

Please note that both apps use the WorkSpaces version of the apps (BannerAdmin.ws.war and BannerAccessMgmt.ws.war) for SSO. You will be configuring those apps and not the plain ones (BannerAdmin.war and BannerAccessMgmt.war). 

Another note is that the “Federation Metadata XML” file downloaded from Entra does not seem to work with these two apps as the identity provider XML metadata file. Instead, use the sample identity provider XML metadata file included in this project.

If you use the “bansecr” account with Banner Access Management, you will need to have this account synced or manually created in your Microsoft Entra tenant.

### Task List for Admin Pages and Access Management

- [ ] [Create an app in Entra](#creating-an-entra-application)
    - [ ] [Configure Entra application for Banner Admin Pages](#configuring-entra-for-banner-admin-pages)
    - [ ] [Configure Entra application for Banner Access Management](#configuring-entra-for-banner-access-management)
- [ ] [Configure a Sign-in Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
- [ ] [Configure Tomcat's Cookie Settings](#configuring-tomcats-cookie-settings)
- [ ] [Locate or create a Java Keystore](#java-keystore-file-for-banner-admin-pages-and-banner-access-management)
- [ ] [Create a Service Provider XML File](#service-provider-xml-metadata-file-for-banner-admin-pages-and-banner-access-management)
- [ ] [Create an Identity Provider XML File](#identity-provider-xml-metadata-file-for-banner-admin-pages-and-banner-access-management)
- [ ] [Configure ESM and deploy application](#deploying-with-esm)
- [ ] [Configure the App Session Timeout](#configuring-the-admin-pages-and-access-management-session-timeout)
- [ ] [Configure the App SAML Token Lifetime](#configuring-the-admin-pages-and-access-management-saml-token-lifetime)

### Configuring Entra for Banner Admin Pages

Use the following settings for creating an app in Entra:

* Entity ID = `banner-admin-test-sp` 
    * This can be whatever you want. Just make it unique to your Entra tenant.
* Reply URL (ACS URL) = `https://server.univ.edu:8443/BannerAdmin.ws/saml/SSO`
    * The URL is case-sensitive. Make sure “SSO” is capitalized at the end.
    * Modify the URL and port to point to your server.
    * **NOTE:** Do not add `/alias/*entity-id*` to the ACS URL for Banner Admin Pages.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Logout URL = `https://server.univ.edu:8443/BannerAdmin.ws/saml/SingleLogout`
    * This URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Include the following attribute:
    * `UDC_IDENTIFIER`

### Configuring Entra for Banner Access Management

Use the following settings for creating an app in Entra:

* Entity ID = `banner-accessmgmt-test-sp` 
    * This can be whatever you want. Just make it unique to your Entra tenant.
* Reply URL (ACS URL) = `https://server.univ.edu:8443/BannerAccessMgmt.ws/saml/SSO`
    * The URL is case-sensitive. Make sure “SSO” is capitalized at the end.
    * Modify the URL and port to point to your server.
    * **NOTE:** Do not add `/alias/*entity-id*` to the ACS URL for Banner Access Management.
* Logout URL = `https://server.univ.edu:8443/BannerAccessMgmt.ws/saml/SingleLogout`
    * This URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Include the following attribute:
    * `UDC_IDENTIFIER`

### Configuring Tomcat's Cookie Settings

When Application Navigator opens a form in Admin Pages, it loads the Admin Pages site within an inline frame. This is considered a cross-site request if Admin Pages is installed on a different server than Application Navigator. Just like any other SSO site, Admin Pages must go through the SSO flow to ensure the user is authenticated. This is mostly an invisible process since you are already logged in to Entra by logging in to Application Navigator. During this process, the browser stores a cookie from login.microsoftonline.com, which is considered a third-party cookie since it does not originate from the Application Navigator server. 

Recent versions of browsers have become stricter about cross-site requests and third-party cookies due to privacy concerns. By default, [browsers will assume the SameSite attribute of Lax on cookies](https://hacks.mozilla.org/2020/08/changes-to-samesite-cookie-behavior/), which restricts usage of inline frames and third-party cookies. To get around this, we must configure [Tomcat's Cookie Processor Component](https://tomcat.apache.org/tomcat-10.1-doc/config/cookie-processor.html) on the Tomcat server to send cookies with the SameSite attribute set to None, which allows for both cross-site and same site requests. This only needs to be configured on Tomcat servers where the apps will be loaded within Application Navigator (ie. Banner Admin Pages, Employee SSB, Finance SSB, or any of the other SSB apps).

This setting works in Google Chrome and Microsoft Edge. Mozilla Firefox also requires [an exception for Application Navigator](#whitelisting-application-navigator-in-mozilla-firefox). 

Configuring this component requires editing `context.xml` and `web.xml`, which can both be found in the `conf` directory of your Tomcat install. Make sure to restart Tomcat after editing these files for the change to take effect.

More info can be found at Ellucian's knowledge base in [Article 000049779](https://elluciansupport.service-now.com/customer_center?id=kb_article_view&sysparm_article=000049779).

#### context.xml

Add the following line within the `<Context>` tags:

```xml
<CookieProcessor sameSiteCookies="none" />
```

#### web.xml

You can leave the `<session-timeout>` variable set to its default value of 30 (minutes). Since BannerAdmin.ws and BannerAccessMgmt.ws contain their own `web.xml` file in the application's `WEB-INF` directory, Tomcat will use the settings in that `web.xml` instead.

Edit the `<session-config>` element to include the `<cookie-config>` element. Since we are using `SameSite=none` for the cookie, the [Secure attribute must be set](https://hacks.mozilla.org/2020/08/changes-to-samesite-cookie-behavior/) on the cookie. Setting the Secure attribute also requires that the [server uses HTTPS](https://yadav-ajay.medium.com/using-httponly-and-secure-cookies-on-web-servers-how-to-do-it-52ccf0eabfb4).

The `<http-only>` setting ensures that the cookie can only be used by the browser and not scripts.

```xml
<session-config>
    <session-timeout>30</session-timeout>
    <cookie-config>
        <http-only>true</http-only>
        <secure>true</secure>
    </cookie-config>
</session-config>
```

### Configuring Banner Admin Pages and Banner Access Management

#### Java Keystore File for Banner Admin Pages and Banner Access Management

Please refer to the [Creating Keystores](#creating-keystores) section to learn how to create a keystore. The same keystore can be used for all of the apps in this guide. Place the Java keystore file in a location on the app server that is readable by Tomcat. For instance, I stored mine in `/u01/app/tomcat/saml` along with my XML metadata files. The directory is owned by the `tomcat` user and group. This file does not need to be placed on the build server.  

#### Service Provider XML Metadata File for Banner Admin Pages and Banner Access Management

For Banner Admin Pages and Banner Access Management, the service provider XML metadata file creation process will be the same as the process for Banner 9 Self-Service apps and Application Navigator. Follow the [Creating a Service Provider XML Metadata File](#creating-a-service-provider-xml-metadata-file) instructions in this guide.

If you are using ESM to deploy these two apps, you will need to store this file on your build server (usually JobSub). Make sure it is readable by ESM.

Ex. `/u02/esmshare/BANNER9WAR/saml_configuration`

#### Identity Provider XML Metadata File for Banner Admin Pages and Banner Access Management

Banner Admin Pages and Banner Access Management cannot use the "Federation Metadata XML" file downloaded from Entra, in my testing. Instead, you must use the sample XML metadata file from the `examples` directory of this project. Please see the [Banner Admin Pages, Banner Access Management, and Banner 8 Self-Service IDP XML Metadata File](#banner-admin-pages-banner-access-management-and-banner-8-self-service-idp-xml-metadata-file) section of [Creating an Identity Provider XML Metadata File](#creating-an-identity-provider-xml-metadata-file) for more instructions.

This file should be stored in the same location as the service provider XML metadata file if you are using ESM. Make sure it is readable by ESM. 

Ex. `/u02/esmshare/BANNER9WAR/saml_configuration`

#### Deploying with ESM

Please note that anytime you make changes to the SAML settings in ESM, you will need to redeploy the application for it to apply the changes. You will then need to reconfigure the [application session timeout](#configuring-the-admin-pages-and-access-management-session-timeout) and [SAML token lifetime](#configuring-the-admin-pages-and-access-management-saml-token-lifetime).

1. Before signing in to ESM, place the service provider metadata and identity provider metadata files somewhere on your build server. This is commonly on JobSub. For example, I created a `saml_configuration` directory within the `BANNER9WAR` directory.
    * Ex. `/u02/esmshare/BANNER9WAR/saml_configuration`  
    * Make sure the new directory and files are owned by the same user and group that the other directories are owned by.

        ```
        chown user:group -R saml_configuration
        ```
    * Failure to do this can lead to failed builds.
2. The keystore file will need to be stored somewhere on your app server that is readable by Tomcat.  
    * Ex. `/u01/app/tomcat/saml`
3. Login to ESM and select your environment.
4. Go to `Env Settings`.
5. Scroll to the `Banner Administrative Pages Configuration` or `Banner Access Management Configuration` section.
6. Fill in the SAML configuration information
    * `Login Authentication Method`
        * Choose `SAML SSO` from the dropdown menu.
    * `Identity Service Url`
        * This field is only for CAS users. Leave this field empty since Entra will be using SAML.
    * `SAML Configuration Files Directory (full path, Jobsub)`
        * Enter the full path to the directory where the service provider metadata and identity provider metadata files reside on the JobSub server.
        * Ex. `/u02/esmshare/BANNER9WAR/saml_configuration`
    * `SAML Service Provider Metadata File Name`
        * Enter the filename of the service provider metadata file. Only the filename is needed, not the full path.
        * Ex. `banner-saml-sp.xml`
    * `SAML Identity Provider Metadata File Name`
        * Enter the filename of the identity provider metadata file. Only the filename is needed, not the full path.
        * Ex. `banner-saml-idp.xml`
    * `SAML Keystore File Name (full path, App Server)`
        * Enter the full path of the keystore file on the app server. The app server is the server hosting Banner Admin Pages or Banner Access Management.
        * Ex. `/u01/app/tomcat/saml/samlkeystore.jks`
    * `SAML Keystore Password`
        * Enter the password to the SAML keystore. A second field will appear once you start entering the password. Retype the password in the second field to confirm the password.
    * `SAML Signing Key Alias`
        * Enter the alias of the certificate within the Java keystore.
    * `SAML Signing Key Password`
        * Enter the password for the signing certificate in the Java keystore. You will need to enter the password twice to confirm the password.
    * `Application Navigator URL`
        * This field is only located under the `Banner Administrative Pages Configuration` section.
        * Enter the URL to your Application Navigator install.
        * Ex. `https://server.univ.edu:8443/applicationNavigator`
7. Click `Save`.
8. Deploy Banner Admin Pages and Banner Access Management using ESM. ESM will bundle the needed configuration and files into the WAR file.

#### Configuring the Admin Pages and Access Management Session Timeout

Admin Pages and Access Management must be configured to have an application session timeout that is a little bit higher than Application Navigator's session timeout. Setting it a little bit higher will account for the logout timer that Application Navigator shows after a user has been idle for the amount of time set in Application Navigator's `seamless.sessionTimeout` setting in GUACONF.

A good way to figure out how long you should set the Tomcat session timeout is to use the following formula. More info on the `seamless.*` settings can be found in the [Application Navigator documentation](https://resources.elluciancloud.com/bundle/banner_appnav_acn_use/page/r_configuration.html). For example, in my environment I use 260 minutes for the session timeout since I have Application Navigator set to have a 4-hour idle session timeout and a 5 minute session timeout notification. (240 minutes + 5 minutes + 15 minutes)

```
session-timeout = seamless.sessionTimeout + seamless.sessionTimeoutNotification + 15 minutes
```

##### web.xml

The `web.xml` file can be found in the `WEB-INF` directory of the deployed BannerAdmin.ws and BannerAccessMgmt.ws directories. I have not found a way to edit this file before deployment with ESM so what I normally do is allow the WAR file to deploy, stop Tomcat, edit the `web.xml` file, then restart Tomcat. Please note that this setting only determines the session timeout for the Tomcat session, not the SAML token lifetime. 

1. Open `BannerAdmin.ws/WEB-INF/web.xml` or `BannerAccessMgmt.ws/WEB-INF/web.xml`.
2. Find the `<session-config>` element.
3. Edit the `<session-timeout>` element.

    ```xml
    <session-config>
        <session-timeout>260</session-timeout>
    </session-config>
    ```
4. Restart Tomcat for the changes to take effect.

#### Configuring the Admin Pages and Access Management SAML Token Lifetime

To prevent mismatched SAML token ages amongst apps, you must configure the `maxAuthenticationAge` property of Banner Admin Pages and Banner Access Management. This should be the same value used for Application Navigator's `maxAuthenticationAge` property within the SAML config.

1. Open `BannerAdmin.ws/WEB-INF/applicationContext.xml` or `BannerAccessMgmt.ws/WEB-INF/applicationContext.xml`
2. Find the bean with `id="webSSOprofileConsumer"`
    * Replace the `webSSOprofileConsumer` line with the following:

        ```xml
            <bean id="webSSOprofileConsumer" class="org.springframework.security.saml.websso.WebSSOProfileConsumerImpl" lazy-init="true">
                <property name="maxAuthenticationAge" value="43200"/> 
            </bean>
        ```
3. Make sure to set the value of the `maxAuthenticationAge` property to the time period set in your [Entra sign-in frequency policy](#creating-a-sign-in-frequency-conditional-access-policy). The value is in seconds (43200 seconds = 12 hours). 
4. Restart Tomcat for the changes to take effect.

#### Testing the Admin Pages' SSO Without Application Navigator

If you would like to test Admin Pages on its own or if you don't have Application Navigator setup for Entra yet, there is a simple way to access a form. It requires that you have another Entra-configured app that you can login to first. I recommend using an incognito/private window so your browser starts with a clean slate and has no previously stored cookies. Please note that this URL is using the `BannerAdmin` app and not the `BannerAdmin.ws` app. This URL should load `GUACONF` once you are done with the SSO flow.

1. Open an incognito/private window.
2. Login to Admin Pages using the /saml/login/initialize page.
    
    Ex. `https://server.univ.edu:8443/BannerAdmin.ws/saml/login/initialize`
3. After logging in, visit Admin Pages using the following URL format. Edit the URL to point to your server.

    Ex. `https://server.univ.edu:8443/BannerAdmin/?form=GUACONF`
4. If successful, you should see the GUACONF form load.

## Banner 8 Self-Service

**NOTE:** As of January 1, 2026, Banner 8 Self-Service has reached end-of-life status by Ellucian. I will leave this section of the guide for anyone that needs it, but I will no longer be updating it as we no longer use it in our environment.

Banner 8 Self-Service uses the SSOManager app to facilitate single sign-on. SSOManager is part of the Banner Enterprise Identity Services (BEIS) package. Documentation for SSOManager can be found within the BEIS documentation.

Configuring SSOManager requires that the WAR file is unpacked, edited, then repacked. Doing so requires that Java (and the jar executable) is installed on the machine that you use to modify the WAR file.

### Task List for Banner 8 Self-Service

- [ ] [Create an app in Entra](#creating-an-entra-application)
    - [ ] [Configuring Entra for Banner 8 Self-Service](#configuring-entra-for-banner-8-self-service)
- [ ] [Configure a Sign-in Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
- [ ] [Locate or create a Java Keystore](#java-keystore-file-for-banner-8-self-service)
- [ ] [Create a Service Provider XML File](#service-provider-xml-metadata-file-for-banner-8-self-service)
- [ ] [Create an Identity Provider XML File](#identity-provider-xml-metadata-file-for-banner-8-self-service)
- [ ] [Configure SSOManager](#configuring-ssomanager)
- [ ] [Configure the Tomcat Session Lifetime](#configuring-the-tomcat-session-timeout-for-banner-8-self-service)
- [ ] [Update GUACONF](#update-guaconf)

### Configuring Entra for Banner 8 Self-Service

Use the following settings for creating an app in Entra:

* Entity ID = `banner-ssb8-test-sp`
    * This can be whatever you want. Just make it unique to your Entra tenant.
    * The BEIS documentation states that the entity ID must be “ssomanager”, but I've had success setting it to something different. If you have a TEST and PROD instance, you will need unique values for each anyway. 
* Reply URL (ACS URL) = `https://server.univ.edu:8445/ssomanager/saml/SSO`
    * The URL is case-sensitive. Make sure “SSO” is capitalized at the end.
    * Modify the URL and port to point to your server.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Logout URL = `https://server.univ.edu:8445/ssomanager/saml/SingleLogout`
    * This URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Include the following attribute:
    * `UDC_IDENTIFIER`

### Java Keystore File for Banner 8 Self-Service

Please refer to the [Creating Keystores](#creating-keystores) section to learn how to create a keystore. The same keystore can be used for all of the apps in this guide. The keystore for SSOManager will be packaged into the WAR file. See step 3 within the [Configuring SSOManager](#configuring-ssomanager) section. 

### Service Provider XML Metadata File for Banner 8 Self-Service

Copy the service provider XML metadata file found in the `examples` directory of this project. Modify it according to the [Creating a Service Provider XML Metadata File](#creating-a-service-provider-xml-metadata-file) instructions in this guide. 

Store this file locally to be used in the [Configuring SSOManager](#configuring-ssomanager) section.

### Identity Provider XML Metadata File for Banner 8 Self-Service

The "Federation Metadata XML" metadata file downloaded from Entra did not work with SSOManager when I tested it. Instead, I used the sample identity provider XML metadata file found in the `examples` directory of this project. Please see the [Banner Admin Pages, Banner Access Management, and Banner 8 Self-Service IDP XML Metadata File](#banner-admin-pages-banner-access-management-and-banner-8-self-service-idp-xml-metadata-file) section of [Creating an Identity Provider XML Metadata File](#creating-an-identity-provider-xml-metadata-file) for more instructions.

Store this file to be used in the [Configuring SSOManager](#configuring-ssomanager) section.

### Configuring SSOManager

1. Copy the `ssomanager.war` file to another location on a local machine or the server. 
2. Unpack the WAR file using the following command:

    ```
    jar xvf ssomanager.war
    ```
3. Copy the Java keystore to the `WEB-INF/classes` directory and rename it to samlKeystore.jks (with an uppercase K)

    ```
    cp samlkeystore.jks WEB-INF/classes/samlKeystore.jks
    ```
    * Overwrite the old file when prompted.
    * **NOTE:** If you don't want to rename the file, just edit the filename in the securityContext.xml file.
4. Edit the `securityContext.xml` file.
    * Find the bean with `id="keyManager"`
        * Edit the following info surrounded in brackets. Remove the brackets.
        
            ```xml
                <bean id="keyManager" class="org.springframework.security.saml.key.JKSKeyManager">
                    <constructor-arg value="classpath:samlKeystore.jks"/>
                    <constructor-arg type="java.lang.String" value="[keystore-password]"/>
                    <constructor-arg>
                        <map>
                            <entry key="[certificate-alias]" value="[private-key-password]"/>
                        </map>
                    </constructor-arg>
                    <constructor-arg type="java.lang.String" value="[certificate-alias]"/>
                </bean>
            ```
5. In `securityContext.xml`, find the bean with `class="org.springframework.security.saml.metadata.ExtendedMetadata"`.
    * Edit the property with `name="signingKey"`. 
    * Set the value attribute to the certificate alias. Remove the brackets.

        ```xml
        <property name="signingKey" value="[certificate-alias]"/>
        ```
6. In `securityContext.xml`, find the bean with `id="webSSOprofileConsumer"`.
    * This will set the SAML token lifetime.
    * Replace with the following lines and set the `maxAuthenticationAge` value (in seconds) to match your [Entra sign-in frequency policy](#creating-a-sign-in-frequency-conditional-access-policy).

        ```xml
        <bean id="webSSOprofileConsumer" class="org.springframework.security.saml.websso.WebSSOProfileConsumerImpl" lazy-init="true">
            <property name="maxAuthenticationAge" value="43200" />
        </bean>
        ```
7. Copy the identity provider XML metadata file to the `WEB-INF/classes` directory.
8. Rename the identity provider XML metadata file to `idp-metadata.xml` and overwrite the old file.

    ```
    mv entra-idp-metadata.xml idp-metadata.xml
    ```
9. Repack the WAR file
    * Navigate to the directory where the WAR file is stored.
    * Use the following command to repack the WAR file:

        ```
        jar uvf ssomanager.war WEB-INF
        ```
10. Deploy the new version of `ssomanager.war`.
11. Once SSOManager is deployed, access the SSOManager configuration website.
    * Go to the `SSB Configuration` tab.
    * Set the mode to `SAML 2.0`.
    * Set UDC ID Indicator to `Cookie`.
    * Set UDC ID Key to `UDC_IDENTIFIER`.
12. Click `Save`.

### Configuring the Tomcat Session Timeout for Banner 8 Self-Service

Self-Service Banner 8's session timeout is configured using Tomcat's own `web.xml` file unlike Application Navigator and Banner 9 SSB apps, which use a value set in GUACONF. 

1. Edit `conf/web.xml` within the Tomcat install directory.
2. Find the `<session-config>` element.
3. Edit the `<session-timeout>` value to an integer in minutes

    ```xml
    <session-config>
        <session-timeout>240</session-timeout>
    </session-config>
    ```

4. Restart the Tomcat server once you are done editing for the setting to apply.

### Update GUACONF

1. Login to Banner Admin Pages.
2. Open `GUACONF`.
3. Select `GLOBAL` for the Application ID.
4. On the Configurations tab, set `banner8.SS.url` to:
    * `https://server.univ.edu:8445/ssomanager/saml/login?relayState=/c/auth/SSB?pkg=`
    * Modify the URL and port to point to your server.
5. On the Self-Service Parameters tab, set the following:
    * `IDMLOGINURI`
        * Set to the Login URL found in the Entra SAML configuration
            * Ex. `https://login.microsoftonline.com/<tenant-id>/saml2`
                * Set the `<tenant-id>` to your Entra tenant ID.
    * `IDMLOGOUTURI`
        * Set to the SSOManager logout URL
            * Ex. `https://server.univ.edu:8445/ssomanager/saml/logout`
            * This URL is case-sensitive.
            * Modify the URL and port to point to your server.
6. Click `Save`.

## AppXtender (Banner Document Management)

OpenText AppXtender is an application that integrates with Banner Document Management. As of version 23, the app was renamed to AppEnhancer. The following setup is referred to as "BDM SSO" by Ellucian and will work up to version 24.4 of AppEnhancer, but please be aware that ["BDM SSO" support is deprecated](https://elluciansupport.service-now.com/customer_center?sys_kb_id=ca1c26a7c337a65488a01d63e40131b0&id=kb_article_view) as of August 21, 2025. For instructions on using the new built-in SSO support for AppEnhancer, please refer to the [AppEnhancer (Banner Document Management) section](#appenhancer-banner-document-management).

To get AppXtender working with Entra, you must first install the SSO files. Instructions to download and install the files can be found in the Ellucian documentation linked in the [Configuring AppXtender](#configuring-appxtender) section.

### Task List for AppXtender

- [ ] [Create an app in Entra](#creating-an-entra-application)
    - [ ] [Configuring Entra for AppXtender](#configuring-entra-for-appxtender)
- [ ] [Configure a Sign-in Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
- [ ] [Locate or create a PKCS #12 Keystore](#pkcs-12-keystore-file)
- [ ] [Configure AppXtender](#configuring-appxtender)
- [ ] [Configure SSO Integration with Banner Admin Pages and AppXtender](#configuring-sso-integration-with-banner-admin-pages-and-appxtender)

### Configuring Entra for AppXtender

* Entity ID = `banner-bdm-test-sp`
    * This can be whatever you want. Just make it unique to your Entra tenant.
* Reply URL (ACS URL) = `https://server.univ.edu/AppXtender/BdmSamlSso`
    * Assume the URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Logout URL = 
    * Leave empty.
* Include the following attribute:
    * `UDC_IDENTIFIER`

### PKCS #12 Keystore File

Please refer to the [Creating a PKCS #12 version of the Java Keystore](#creating-a-pkcs-12-version-of-the-java-keystore) section to create a PKCS #12 version of the Java keystore. Place the file in the AppXtender install directory. This directory will also have the `bdm.sso.config` file that needs to be edited.

### Configuring AppXtender

1. When creating the Entra application, add the following URL as the “Reply URL (Assertion Consumer Service URL)”. Modify as needed for your server.
    * Ex. `https://appxtender.univ.edu/AppXtender/BdmSamlSso`
2. Install the BDM SSO Files.
    * This is already well covered by Ellucian in their documentation. Please visit [this link](https://resources.elluciancloud.com/bundle/banner_bdm_acn_install/page/t_install_bdm_sso_files.html) for more information.
    * Follow the Ellucian documentation to edit the “Login.cshtml” and “Index.cshtml” file. 
3. Copy the PFX keystore to the AppXtender install location.
4. Locate the `bdm.sso.config` file within the AppXtender install location. Edit the following tags:
    * `SsoMode`
        * Set to `SAML2`.
        * Ex. `<SsoMode>SAML2</SsoMode>`
    * `IdpSsoUrl`
        * Set to the `Login URL` found in Box 4 of the Entra SAML configuration page. You can also use the URL in the example, but make sure to replace the tenant ID with your own.
        * Ex. `<IdpSsoUrl>https://login.microsoftonline.com/*tenant-id*/saml2</IdpSsoUrl>`
    * `ServiceProviderId`
        * Set to the entity ID of the Entra application. This can be found in Box 1 of the Entra SAML configuration page.
        * Ex. `<ServiceProviderId>banner-bdm-test-sp</ServiceProviderId>`
    * `EncryptedAssertions`
        * Set to false.
        * Ex.`<EncryptedAssertions>false</EncryptedAssertions>`
    * `IdpPublicKey`
        * Download the `Certificate (Raw)` file from Box 3 in the Entra SAML configuration page. 
            * Place this file in the AppXtender install directory.
        * Set the value to the filename of the certificate.
        * Ex. `<IdpPublicKey>entra-idp.cer</IdpPublicKey>`
    * `IdpPublicKeyPassword`
        * Leave this empty as the downloaded certificate file from Entra has no password.
        * Ex. `<IdpPublicKeyPassword></IdpPublicKeyPassword>`
    * `SpPrivateKey`
        * Set to the PFX filename that was copied earlier to the AppXtender install directory.
        * Ex. `<SpPrivateKey>samlkeystore.pfx</SpPrivateKey>`
    * `SpPrivateKeyPassword`
        * Enter the password of the PFX file.
        * Ex. `<SpPrivateKeyPassword>keystorepassword</SpPrivateKeyPassword>`
    * `ArtifactServiceUrl`
        * Enter the URL for AppXtender.
        * Ex. `<ArtifactServiceUrl>https://server.univ.edu/AppXtender</ArtifactServiceUrl>`
    * `UDCIDAttributeName`
        * Set to the name of the attribute being sent over from Entra. This is commonly set to “UDC_IDENTIFIER”.
        * Ex. `<UDCIDAttributeName>UDC_IDENTIFIER</UDCIDAttributeName>`
5. Save the `bdm.sso.config` file.
6. Restart IIS.
7. Use the following URL format to access the site via SSO:
    * Replace `DataSourceName` with the name of your data source in AppXtender. (ie. TEST, PROD, etc)
    * Ex. `https://server.univ.edu/AppXtender/DataSources/*DataSourceName*/?sso=true&DSN=*DataSourceName*`

### Configuring SSO Integration with Banner Admin Pages and AppXtender
1. Go to `EXAINST` in Banner Admin Pages.
2. Set the ApplicationXtender Web Access Root value:
    * Modify the URL to point to your AppXtender instance 
    * Ex. `https://server.univ.edu/AppXtender/ISubmitQuery.aspx?sso=true`
3. Set the SSO Mapping to `External User ID`.
4. Click `Save`.

## AppEnhancer (Banner Document Management)

OpenText AppEnhancer is an application that integrates with Banner Document Management. The application was formerly named OpenText AppXtender and was renamed for version 23. One of the new features of AppEnhancer is built-in support for single sign-on. Please be aware that Ellucian refers to the old way of integrating SSO as "BDM SSO" and the new way as "AE SSO". AE SSO is now the preferred method of SSO integration as [BDM SSO support was deprecated](https://elluciansupport.service-now.com/customer_center?sys_kb_id=ca1c26a7c337a65488a01d63e40131b0&id=kb_article_view) on August 21, 2025.

If you were previously using BDM SSO with AppEnhancer, please see the [Migration from BDM SSO to AE SSO](https://elluciansupport.service-now.com/customer_center?sys_kb_id=ca1c26a7c337a65488a01d63e40131b0&id=kb_article_view) guide by Ellucian. You will need to remove the SSO code previously added to the AppEnhancer code as well as a few files. Make sure you restart IIS after removing the files.

AppEnhancer natively supports a few SSO protocols like SAML2, CAS, and ADFS. For this guide, we will be using SAML2. Both AppEnhancer Web Access and AppEnhancer Admin support SSO and will be covered in this guide. 

### Task List for AppEnhancer

- [ ] [Create an app in Entra](#creating-an-entra-application)
    - [ ] [Configuring Entra for AppEnhancer Web Access](#configuring-entra-for-appenhancer-web-access)
    - [ ] [Configuring Entra for AppEnhancer Admin](#configuring-entra-for-appenhancer-admin)
- [ ] [Configure a Sign-in Frequency Conditional Access Policy](#creating-a-sign-in-frequency-conditional-access-policy)
- [ ] [Create the AppEnhancer SSO Certificate](#creating-the-appenhancer-sso-certificate)
- [ ] [Configure AppEnhancer Web Access](#configuring-appenhancer-web-access)
- [ ] [Configure AppEnhancer Admin](#configuring-appenhancer-admin)
- [ ] [Migrate Existing BDM SSO Users to AppEnhancer SSO](#migrate-existing-bdm-sso-users-to-appenhancer-sso)
- [ ] [Configure SSO Integration with Banner Admin Pages and AppEnhancer](#configure-sso-integration-with-banner-admin-pages-and-appenhancer)

### Creating the AppEnhancer SSO Certificate

To perform a SSO login, AppEnhancer Web Access must use an SSL certificate for SAML request verification. The OpenText documentation recommends using the same certificate as the web host server, but another possibility is using a self-signed certificate that can be valid for much longer. The PowerShell script I have included in this project creates a self-signed certificate that is valid for 10 years. The public key will need to be exported and uploaded to Entra.

Using the server's SSL certificate is also an option. However, do note that you will need to move the certificate from the WebHosting certificate store to the Personal certificate store. You will also need to update the certificate fingerprint within the web.config files and upload the new certificate to Entra every time you renew the certificate. This is usually a yearly task. Using a self-signed certificate has the advantage of not having to worry about the certificate for a long time.

#### Create a Self-Signed Certificate for AppEnhancer SSO Request Signing

I have included a Powershell script in the [scripts](scripts/) directory of this repository called [iis_self_signed_cert.ps1](scripts/iis_self_signed_cert.ps1). The purpose of this script is to create a self-signed certificate that lasts for 10 years. This prevents having to worry about updating the certificate every year when the server SSL certificate expires. The script first creates a self-signed certificate in the Personal certificate store and also makes a copy of the certificate to the Trusted Root Certification Authorities certificate store so it can be trusted. Otherwise, AppEnhancer will give an error about trusting the private key.

1. Open PowerShell as an Administrator.
2. Edit the `iis_self_signed_cert.ps1` script found in the [scripts](scripts/) directory of this repository. Replace `iis.server.edu` with the hostname of your AppEnhancer server, then run the script.
3. After running the command, the certificate Thumbprint will be printed to the screen. Save this thumbprint for the [Configuring AppEnhancer Web Access](#configuring-appenhancer-web-access) and [Configuring AppEnhancer Admin](#configuring-appenhancer-admin) sections.

#### Export the Certificate Public Key

1. Open the Certificates app in Windows.
2. Under Personal > Certificates, find the certificate with `AppEnhancer SSO Certificate` as the Friendly Name.
3. Right click, go to `All Tasks` > `Export…`
4. Click `Next`.
5. Select `No, do not export the private key`.
6. Click `Next`.
7. Select `Base-64 encoded X.509 (.CER)`.
8. Click `Next`.
9. Choose a location to store the exported certificate.
10. Click `Next`.

#### Upload the SAML Verification Certificate

**NOTE:** You may only need to upload the certificate to the AppEnhancer Web Access Entra app. By accident, I discovered that AppEnhancer Admin 24.4 still worked without the public key uploaded to Entra and only the certificate thumbprint added to web.config. It's possible that this is a bug and you may need to upload the public key to Entra in future versions.

1. Open the Entra app
2. Click on `Single Sign-on`
3. Go to the `SAML certificates` section
4. Click on Edit next to Verification Certificates
5. Enable `Require verification certificates` and `Allow requests signed with RSA-SHA1`
6. Click `Upload Certificate` and locate the exported public key.
7. Click `OK`.

### Configuring Entra for AppEnhancer Web Access

* Entity ID = `banner-appenhancer-test-sp`
    * This can be whatever you want. Just make it unique to your Entra tenant.
* Reply URL (ACS URL) = `https://server.univ.edu/AppEnhancer/account/Saml2SingleSignOnHandler`
    * Assume the URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Logout URL = 
    * Leave empty. The BDM documentation does not mention a logout URL.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Include the following attribute:
    * `UDC_IDENTIFIER`
    * `username` (use the Entra attribute which matches usernames in AppEnhancer)

### Configuring Entra for AppEnhancer Admin

* Entity ID = `banner-appenhancer-admin-test-sp`
    * This can be whatever you want. Just make it unique to your Entra tenant.
* Reply URL (ACS URL) = `https://server.univ.edu/AppEnhancerAdmin/account/Saml2SingleSignOnHandler`
    * Assume the URL is case-sensitive.
    * Modify the URL and port to point to your server.
* Sign on URL =
    * Leave empty.
* Relay State = 
    * Leave empty.
* Logout URL = 
    * Leave empty.
* Include the following attribute:
    * `UDC_IDENTIFIER`
    * **NOTE:** The username attribute is not needed for AppEnhancer Admin.

### Configuring AppEnhancer Web Access

AppEnhancer Web Access' SAML configuration is done in the `web.config` file. It can be found in the application directory. For example, you may find this file at `C:\inetpub\wwwroot\AppEnhancer\web.config`. Open this file in a text editor. IIS must be restarted for any changes to take effect.

1. Find the `<externalAuth>` element.
    1. Uncomment the entire `<externalAuth>` element.
    2. Comment out the “cas” and “adfs” providers.
    3. Make sure the “saml2” provider is uncommented.
2. Find the `<saml2ClientConfig>` element.
    1. Uncomment the entire element.
    2. Edit the following settings:
        *  servername
            * `https://server.univ.edu`
        * attributeMap_Usrname
            * `username`
        * attributeMap_Securid
            * `UDC_IDENTIFIER`
        * issuer
            * ex. `banner-appenhancer-test-sp`
            * *NOTE:* Change this to the Identifier (Entity ID) setup in Entra.
        * saml2server
            * `https://login.microsoftonline.com/*tenant-id*/saml2`
        * assertionConsumerServiceIndex
            * `-1`
        * saml2ServerSloEndpoint
            * `https://login.microsoftonline.com/*tenant-id*/saml2`
        * nameIDPolicy
            * `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`
        * certificateValidator
            * `None`
        * clientCertificateThumbprint
            * This is the self-signed certificate thumbprint that was generated from the PowerShell script. If you ran the PowerShell script during this install, you may still have it on hand. Otherwise use the next step to get the thumbprint.
            * If needed, get the `AppEnhancer SSO Certificate` thumbprint by opening the Certificates app in Windows. 
                * Navigate to `Personal` > `Certificates`.
                * Double click on the cert with the Friendly Name of `AppEnhancer SSO Certificate`.
                * Go to the `Details` tab.
                * Scroll down to the `Thumbprint` field.
                * Copy the thumbprint value.
            * **NOTE:** This is a self-signed cert that is valid for 10 years. So you won’t need to update it for a while. If you're using the server's SSL certificate, it will need to be updated when it expires, which is usually every year.
        * isCasServer
            * `false`
        * ignoreGroups
            * `true`
3. Set the `WxCryptoKey` key to the same value as the Single Sign-On Key in `EXAINST`. See [Configure SSO Integration with Banner Admin Pages and AppEnhancer](#configure-sso-integration-with-banner-admin-pages-and-appenhancer).
4. Save the file.
5. Restart IIS.
6. Test the SSO login by going to the app URL and clicking the SAML2 link or using the [SSO direct link](#direct-linking-to-appenhancer).

### Configuring AppEnhancer Admin

#### Add User to AppEnhancer Admin

Before a user can login to AppEnhancer Admin, they must be added as a user to the application.

1. Login to AppEnhancer Admin as `sysop` or another administrative user that has access to the `Roles Management` page.
2. Expand the `Roles Management` then click on the data source you would like to modify.
3. Click on the `Role Type` you want to assign to the user.
4. Click on the `Add` button.
5. Search for the user then click on the row with the user's info.
6. Click `OK`.
7. Click `Save`.

#### Edit AppEnhancer Admin's Configuration File

AppEnhancer Admin's SAML configuration is done in the `web.config` file. It can be found in the application directory. For example, you may find this file at `C:\inetpub\wwwroot\AppEnhancerAdmin\web.config`. Open this file in a text editor. IIS must be restarted for any changes to take effect.

1. Find the `<externalAuth>` element.
    1. Uncomment the entire `<externalAuth>` element.
    2. Comment out the “cas” and “adfs” providers.
    3. Make sure the “saml2” provider is uncommented.
2. Find the `<saml2ClientConfig>` element.
    1. Uncomment the entire element.
    2. Edit the following settings:
        *  servername
            * `https://server.univ.edu`
        * attributeMap_Securid
            * `UDC_IDENTIFIER`
        * issuer
            * ex. `banner-appenhancer-admin-test-sp`
            * **NOTE:** Change this to the Identifier (Entity ID) setup in Entra.
        * saml2server
            * `https://login.microsoftonline.com/*tenant-id*/saml2`
        * assertionConsumerServiceIndex
            * `-1`
        * saml2ServerSloEndpoint
            * `https://login.microsoftonline.com/*tenant-id*/saml2`
        * nameIDPolicy
            * `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`
        * certificateValidator
            * `None`
        * clientCertificateThumbprint
            * This is the self-signed certificate thumbprint that was generated from the PowerShell script. If you ran the PowerShell script during this install, you may still have it on hand. Otherwise use the next step to get the thumbprint.
            * If needed, get the `AppEnhancer SSO Certificate` thumbprint by opening the Certificates app in Windows. 
                * Navigate to `Personal` > `Certificates`
                * Double click on the cert with the Friendly Name of `AppEnhancer SSO Certificate`.
                * Go to the `Details` tab.
                * Scroll down to the `Thumbprint` field.
                * Copy the thumbprint value.
            * **NOTE:** This is a self-signed cert that is valid for 10 years. So you won’t need to update it for a while. If you're using the server's SSL certificate, it will need to be updated when it expires, which is usually every year.
        * isCasServer
            * `false`
3. Set the `WxCryptoKey` key to the same value as the Single Sign-On Key in `EXAINST`. See [Configure SSO Integration with Banner Admin Pages and AppEnhancer](#configure-sso-integration-with-banner-admin-pages-and-appenhancer).
4. Save the file.
5. Restart IIS.
6. Test the SSO login by going to the app URL and clicking the SAML2 link.

### Migrate Existing BDM SSO Users to AppEnhancer SSO

If you are migrating from BDM SSO to AppEnhancer SSO, you must update the AE_LOGIN table to switch each user's PROVIDERID field to the new provider ID and insert the user's UDC Identifier into the SECURID field. [Ellucian has provided ample documentation](https://elluciansupport.service-now.com/customer_center?id=kb_article&sysparm_article=KB000511350) on this process so I will not cover it here. The aforementioned page includes a SQL script that can be run to simplify this process.

### Configure SSO Integration with Banner Admin Pages and AppEnhancer

1. Go to `EXAINST` in Banner Admin Pages.
2. Set the ApplicationXtender Web Access Root value:
    * Modify the URL to point to your AppEnhancer instance. 
    * **NOTE:** The setting in `EXAINST` still refers to the application as AppXtender.
    * Ex. `https://server.univ.edu/AppEnhancer/ISubmitQuery.aspx?ExternalLogin&ssoProvider=SAML2`
3. Set the SSO Mapping to `External User ID`.
4. Set the Single Sign-On Key to a password of your choosing. This will need to be used for the `WxCryptoKey` key in both AppEnhancer Web Access and AppEnhancer Admin's web.config files.
5. Click `Save`.

### Direct Linking to AppEnhancer

You may link directly to the AppEnhancer SSO page (service provider initiated login) by using the following URL format. This will allow users to click the link and be automatically signed in to AppEnhancer if they are already authenticated to your SSO tenant.

https://server.univ.edu/AppEnhancer/?ExternalLogin&ssoProvider=SAML2

**NOTE:** This URL is similar to the one used for EXAINST, but does not include "ISubmitQuery.aspx". Using the EXAINST URL will not work for direct linking.

**NOTE:** There does not seem to be a direct link URL for AppEnhancer Admin.