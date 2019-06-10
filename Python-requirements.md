Every Python project you do should come with a `requirements.txt` that specifies the project's dependencies. You could write it yourself, but there are easier ways.

## 1. Install `pipreqs`
```bash
sudo pip install pipreqs
```

If the project is written in Python 3, you may need to force the use of `pip3`. For some reason `sudo` and `pip3` don't seem to work well together, but there is an easy workaround:
```bash
sudo python3 -m pip3 install pipreqs
```

## 2. Generate `requirements.txt`
```bash
cd /path/to/project
pipreqs .
```

This will create the `requirements.txt` file in your project's root folder.

## 3. Install dependencies
Once you have the `requirements.txt` file, you can install all the dependencies whenever you need with:
```bash
pip install -r requirements.txt
```