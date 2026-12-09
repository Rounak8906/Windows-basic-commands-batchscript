# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"
<img width="478" height="52" alt="image" src="https://github.com/user-attachments/assets/6a8c0901-e3e8-45c4-a7cd-b049b64edca2" />

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="615" height="61" alt="image" src="https://github.com/user-attachments/assets/137fb718-e9fb-4cff-989b-7d8caeffcadd" />

## COMMAND AND OUTPUT


Create the file Rose.txt
<img width="675" height="47" alt="image" src="https://github.com/user-attachments/assets/f10ce618-ae4c-4545-a2cc-a55a33f4f519" />

## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection
<img width="857" height="57" alt="image" src="https://github.com/user-attachments/assets/81f05ba6-8a4f-4412-8f28-6ba835adf959" />

## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
<img width="763" height="63" alt="image" src="https://github.com/user-attachments/assets/5b362ea4-82d9-4abc-a6ec-e8ba4756ea37" />

## COMMAND AND OUTPUT

Remove the file hello1.txt
<img width="815" height="47" alt="image" src="https://github.com/user-attachments/assets/0aba0f3b-1ba0-4c4b-b1ea-0c758b88768b" />

## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory
<img width="595" height="65" alt="image" src="https://github.com/user-attachments/assets/49b00953-25b9-49ef-acd3-e6a941fc2550" />

## COMMAND AND OUTPUT

List out all the associated file extensions 
<img width="943" height="767" alt="image" src="https://github.com/user-attachments/assets/4d1511a6-c9de-48f5-a890-d60bbd1f66f4" />

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt
<img width="687" height="150" alt="image" src="https://github.com/user-attachments/assets/c2be8f13-0a5e-4ec8-b2a0-a7f859cc5fd4" />

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```
@echo off
set "name=John"
echo Hello, %name%
pause
```



## OUTPUT

<img width="740" height="102" alt="image" src="https://github.com/user-attachments/assets/f1e80bdf-3c18-41fe-bef3-0d71f51af77e" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
@echo off

:START
set /p "num=Enter a number: "
set /a "remainder=num %% 2"

if not "%remainder%"=="0" (
    echo The number %num% is ODD
) else (
    echo The number %num% is NOT ODD
)

:CHOICE
set /p "choice=Do you want to check another number? (Y/N): "

if /I "%choice%"=="Y" goto START
if /I "%choice%"=="N" goto END

echo Invalid choice. Please enter Y or N.
goto CHOICE

:END
echo Thank you!
pause
```

## OUTPUT

<img width="951" height="330" alt="image" src="https://github.com/user-attachments/assets/1a085a4b-cef3-4d37-95ab-d6fece607ca5" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


```
@echo off
for /L %%i in (1,1,5) do echo Number: %%i
pause
```

## OUTPUT


<img width="862" height="180" alt="image" src="https://github.com/user-attachments/assets/e95aa093-21ca-471c-8efb-45d161ac64b3" />


Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

```
@echo off
if exist "%~dp0sample.txt" (
    echo sample.txt exists
) else (
    echo sample.txt does not exist
)
pause
```


## OUTPUT

<img width="1067" height="125" alt="image" src="https://github.com/user-attachments/assets/3febbeb3-6b70-43ec-94ae-9efb22d423c4" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

```
@echo off

:MENU
cls
echo ===== MENU =====
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
echo =================
set /p "choice=Enter your choice: "

if "%choice%"=="1" goto HELLO
if "%choice%"=="2" goto CREATE
if "%choice%"=="3" goto EXIT

echo Invalid choice!
pause
goto MENU

:HELLO
echo Hello, World!
pause
goto MENU

:CREATE
> "%~dp0newfile.txt" echo This is a new file
echo File created successfully!
pause
goto MENU

:EXIT
echo Goodbye!
exit /b
```


## OUTPUT

<img width="1028" height="365" alt="image" src="https://github.com/user-attachments/assets/3cd0ddb3-d454-48ce-97e3-d0fb9dee9ca0" />


<img width="956" height="367" alt="image" src="https://github.com/user-attachments/assets/276c5b2a-5659-415a-917b-e8edfae5352f" />


<img width="1072" height="352" alt="image" src="https://github.com/user-attachments/assets/498d8f8e-ea31-4363-8f51-6084491eae97" />


# RESULT:
The commands/batch files are executed successfully.

