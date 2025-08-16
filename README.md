
# Smart Mirror
A Raspberry Pi-powered smart mirror that displays news, weather, and time.

## Installation and Updating
### Code


If you have git installed, clone this repository:

```
git clone https://github.com/07SAIF07/SMART-MIRROR.git
```

Or download a zip file containing the project from the repository page.

Navigate to the folder for the repository

```
cd Smart-Mirror
```

### Install your dependencies 
make sure you have [pip](https://pip.pypa.io/en/stable/installing/) installed before doing this


```
pip install -r requirements.txt
```

You may also need to install `python-imaging-tk`:

```
sudo apt-get install python-imaging-tk
```

### Add your api token

Edit `smartmirror.py` and replace `weather_api_token` with your API token from your weather provider.


## Running
To start the application, run the following command in this folder:

```
python smartmirror.py
```


## Features
- Displays current weather, news, and time
- Customizable interface and assets
- Designed for Raspberry Pi and similar devices

## Assets

Weather and news icons are located in the `assets/` directory.

