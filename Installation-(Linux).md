_This guide is made for Debian- and Ubuntu-based Linux distributions._

1. **Install Python, pip and virtualenv**  

   1. Install Python and pip

      ```sh
      sudo apt update
      sudo apt install python3-dev python3-pip
      ```

   2. Install virtualenv

      ```sh
      sudo pip3 install -U virtualenv
      ```

2. **Clone this repository**  

   ```sh
   git clone https://github.com/gugl-center/sciote.git
   ```

3. **Create a virtualenv in the repo folder**  

   ```sh
   cd sciote
   virtualenv -p python3 ./venv
   ```

4. **Activate the virtualenv**

   ```sh
   source ./venv/bin/activate
   ```

   You will see the `(venv)` tag prefixing your cmd prompt. To later
   deactivate the virtualenv, run

   ```sh
   deactivate
   ```

5. **Upgrade pip and install requirements**

   ```sh
   pip install --upgrade pip
   pip install -r requirements.txt
   ```