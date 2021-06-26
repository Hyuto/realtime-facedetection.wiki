Here how to run `Realtime Face Detection` for Absulute Beginners

## 1. Open Terminal

Open your terminal. You can choose either one that's installed on your machine. On Windows 10 you can simply press `SHIFT+RIGHT CLICK` on directory you like to open and select `Open PowerShell Window here` to open `PowerShell` terminal

![Open PowerShell](https://raw.githubusercontent.com/Hyuto/realtime-facedetection/master/assets/Open%20PowerShell.png)

## 2. Clone the Repositories

There are many ways to do this. If you have already installed git on your machine you can use it to clone this res by running command.

```git
git clone https://github.com/Hyuto/realtime-facedetection.git
```

If you don't have git installed you can just download it as `ZIP` file [Here](https://codeload.github.com/Hyuto/realtime-facedetection/zip/v1.0.3) and extract it right away.

## 3. `cd` to `realtime-facedetection` Folder

You can simply copy the directory location on the head of explorer

![Copy dir](https://raw.githubusercontent.com/Hyuto/realtime-facedetection/master/assets/Copy%20dir.png)

and paste it to your terminal and hit `Enter` to run it.

```
cd "C:\Users\Wahyu Setianto\Downloads\realtime-facedetection-master"
```

## 4. Install Requirements

> :warning: **Stable and Strong Internet Connection Needed**: If you haven't installed `tensorflow` and `Open CV` it would take roughly **600MB** to install

Install Requirements via pip by running this command to your terminal

```
pip install -r requirements.txt
```

## 5. Open `config.json`

You can simply open it by running this command to open `config.json` in `notepad`

```
notepad config.json
```

## 6. Add value inside array of `PERSONS`

You can fill it by your name or anything.

![Set PERSONS name](https://raw.githubusercontent.com/Hyuto/realtime-facedetection/master/assets/set%20person%20name.png)

you can set it for more than 1 person by adding their names.

```json
"PERSONS":[
    "Hyuto",
    "Hyuto_Friend_1",
    "etc"
]
```

## 7. Save and Run

Save the changes of `config.json` in you can type `CTRL+S` for shortcut key and then close the notepad. And the last step is run the `setup.py` by running command.

```
python setup.py run
```

that's it all you've to do now is follow the instruction on your terminal.

Here's example log

![Example Log](https://raw.githubusercontent.com/Hyuto/realtime-facedetection/master/assets/Example%20Log_2.png)