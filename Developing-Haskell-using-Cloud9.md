Create a group
name the group as haskell. Assign Administratoraccess to this group.

create an user
name it as haskell-user
make sure it has the access as shown below
![image](https://user-images.githubusercontent.com/1590866/160417054-87d45098-1743-4d34-9816-fbb7fd3c7d07.png)
save the user file credential.

Sign in to AWS using the haskell-user created
you can get the login from CSV file you saved during haskell-user creation.

https://376120723223.signin.aws.amazon.com/console

once you sign in using new user, you can create cloud9 instance for development.

# Create Cloud9 Instance

![image](https://user-images.githubusercontent.com/1590866/160421915-ecea62bc-7c24-4fe5-bd1f-dd243e5cd6cf.png)

Choose Ubuntu Server 18.04 LTS
![image](https://user-images.githubusercontent.com/1590866/160422086-6f358056-0f98-4d0d-ba46-ff6b6ebf0a98.png)

# Increase EBS Volumn
By default the storage size is 10GB. This is not enough to install GHC. You need to increase the volumne to 32 GB.
Once you have increase the storage, you need to reboot the instance then the new storage will be reflected when you 
view it useing "df -h" command.

# Install Haskell

```
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
```

Once Haskell installed successfully you shall see below message. You shall restart your instance when running ghci hit an error.
```
All done!

To start a simple repl, run:
  ghci

To start a new haskell project in the current directory, run:
  cabal init --interactive

To install other GHC versions and tools, run:
  ghcup tui

If you are new to Haskell, check out https://www.haskell.org/ghcup/install/#first-steps
haskell-user:~/environment $ 
```

Create a new user
```
sudo adduser example
sudo adduser example sudo
```

# Setup Git

```
git --version
git config --global user.name "Your Name"
git config --global user.email "youremail@domain.com"
```

You can see the list of current configuration by using bellow statement
```
git config --list
```
To clone this repository you can run below statement. If it asked the password then enter token from your token generated in the Authentication.
```
git clone https://github.com/setiamanlhc/haskell.git
```
If you want to preserve your token
```
git config --global credential.helper cache
```
To clear saved token
```
git clone https://github.com/setiamanlhc/haskell.git
```

