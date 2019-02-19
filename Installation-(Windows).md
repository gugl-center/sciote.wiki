1. **Install Python, pip and virtualenv**  
   Install Python from the [official website](https://www.python.org/) and run
   the following command in the command line:

   ```bat
   pip3 install -U pip virtualenv
   ```
2. **Clone this repository**  

   ```bat
   git clone https://github.com/gugl-center/sciote.git
   ```

3. **Create a virtualenv in the repo folder**  

   ```bat
   cd sciote
   virtualenv --system-site-packages -p python3 ./venv
   ```

4. **Activate the virtualenv**

   ```bat
   .\venv\Scripts\activate
   ```

   You will see the `(venv)` tag prefixing your cmd prompt. To later
   deactivate the virtualenv, run

   ```bat
   deactivate
   ```

5. **Upgrade pip and install requirements**

   ```bat
   pip install --upgrade pip
   pip install -r requirements.txt
   ```