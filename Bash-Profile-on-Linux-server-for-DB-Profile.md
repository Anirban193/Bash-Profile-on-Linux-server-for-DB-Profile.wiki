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











