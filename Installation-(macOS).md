1. **Install Python, pip and virtualenv**  

   1. Install Homebrew  

      ```sh
      /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
      export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
      ```

   2. Install Python  

      ```sh
      brew update
      brew install python
      ```

   3. Install virtualenv  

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
   virtualenv --system-site-packages -p python3 ./venv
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