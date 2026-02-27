# Introduction

In Linux servers, the .bash_profile file is used to define environment variables and settings that are automatically loaded when a user logs in.

For Oracle Database, proper Bash profile configuration ensures:

* Correct Oracle Home usage
* Proper ORACLE_SID setup
* PATH configuration
* Easy database administration

Without correct environment variables, Oracle commands like sqlplus, rman, or lsnrctl will not work properly.

# Location of Bash Profile

For Oracle user:
<img width="834" height="207" alt="image" src="https://github.com/user-attachments/assets/125ffe93-8c32-4ac8-8de3-4100be552cbc" />

### To edit:

<img width="496" height="56" alt="image" src="https://github.com/user-attachments/assets/ef65af10-bbbf-4e59-8056-4bf65afb4739" />

### After editing, reload:

<img width="593" height="54" alt="image" src="https://github.com/user-attachments/assets/5ef77336-10b0-471f-a9b3-ffe5fd97202f" />

# Important Environment Variables for Oracle DB

## ORACLE_BASE

### Defines base directory for Oracle installation.

<img width="690" height="35" alt="image" src="https://github.com/user-attachments/assets/5965988b-ed9c-484c-ae88-5c4352ad6605" />

## ORACLE_HOME

### Defines location of Oracle binaries.

### Example (19c):

<img width="938" height="45" alt="image" src="https://github.com/user-attachments/assets/79521fae-1c6c-4408-9dae-6ceedcda4e55" />

## ORACLE_SID

### Defines database instance name.

<img width="530" height="33" alt="image" src="https://github.com/user-attachments/assets/5aacac39-1490-4200-93fd-706406333c12" />

### Check SID:

<img width="502" height="87" alt="image" src="https://github.com/user-attachments/assets/aeb4f370-9b7c-42fb-a6bd-877acf31b64b" />

## PATH

### Add Oracle binaries to PATH.

<img width="707" height="49" alt="image" src="https://github.com/user-attachments/assets/65223ab1-472b-457a-a259-6df2ed13218b" />

## LD_LIBRARY_PATH

### Required for Oracle shared libraries.

<img width="924" height="37" alt="image" src="https://github.com/user-attachments/assets/d282f3a2-c33b-41c0-98ae-d437492ca76f" />

# Sample .bash_profile for Database Server

## Before making any changes in .bash_profile, we must take backup of this.

<img width="736" height="52" alt="image" src="https://github.com/user-attachments/assets/15056307-4923-4479-a051-65e602294150" />
<img width="712" height="41" alt="image" src="https://github.com/user-attachments/assets/6af1bf88-bfa5-487b-a690-3b1c883f5652" />

## Now, modifying the .bash_profile
<img width="466" height="28" alt="image" src="https://github.com/user-attachments/assets/b808671e-1603-41d1-a536-8308d22f683b" />

<img width="563" height="506" alt="image" src="https://github.com/user-attachments/assets/322b8211-dd67-4b22-a8d9-e9993e727bc7" />
<img width="634" height="372" alt="image" src="https://github.com/user-attachments/assets/a4116a04-c71a-4843-a23d-963c4e16d236" />
<img width="796" height="353" alt="image" src="https://github.com/user-attachments/assets/f49d6052-9f37-41cd-a1eb-86a6439af20d" />

## Now, editing the .PROD_PROFILE
<img width="521" height="31" alt="image" src="https://github.com/user-attachments/assets/48b26425-8330-4220-b524-52337dc135df" />
<img width="842" height="374" alt="image" src="https://github.com/user-attachments/assets/d47c4eba-d390-40fa-bd79-a35f7f9ddea2" />
<img width="692" height="464" alt="image" src="https://github.com/user-attachments/assets/9f7a2a9f-b4f8-4fc2-8d6d-b47fad7bf6a6" />
<img width="717" height="31" alt="image" src="https://github.com/user-attachments/assets/82176248-f797-436f-88cd-cbba9c18fd25" />

# Verifying Configuration
<img width="1148" height="489" alt="image" src="https://github.com/user-attachments/assets/e1b77c49-f730-4a9f-ac50-334205d5a982" />

# Now, lets add path of alertlog file in .bash_profile, so that we can run it automatically.

<img width="525" height="41" alt="image" src="https://github.com/user-attachments/assets/583b588f-1faf-4b6a-8a90-7224951f1493" />
<img width="920" height="491" alt="image" src="https://github.com/user-attachments/assets/242cf4ff-e839-41f9-8aa6-d7268dfdf04b" />
<img width="772" height="352" alt="image" src="https://github.com/user-attachments/assets/d5d6ba32-3aa6-4149-a83c-4d156e003d88" />

## Lets test now.

<img width="881" height="536" alt="image" src="https://github.com/user-attachments/assets/1f3f928a-9b17-4632-94db-209755642887" />
<img width="1220" height="543" alt="image" src="https://github.com/user-attachments/assets/63d3b9ae-e407-472e-8e18-5807af90eb81" />
<img width="631" height="534" alt="image" src="https://github.com/user-attachments/assets/ae88b52a-e0f5-4d87-8800-bea17b06ae5f" />
<img width="1223" height="532" alt="image" src="https://github.com/user-attachments/assets/3a4b0243-4499-40c1-a9e2-053bcea95e86" />
<img width="1233" height="534" alt="image" src="https://github.com/user-attachments/assets/50444005-c94f-416e-b95a-cd590d59f094" />

















