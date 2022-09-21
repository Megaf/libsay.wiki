**(Under Construction)**
# libsay
A library and toolbox that adds text formatting and decoration to your shell or script.

It cat automagically parse existing text, adding highlights and effects for a colourful and vibrant text output for your shell or console based program output.

## About
Once `libsay` imported to your shell or project, this library will add many commands that will allow you draw lines of different styles, use pre-defined text colours and effects to highlight your text, add decorations of different styles around the text.

The library can be further extended by making use of styles and commands add-ons.

## Usage
After `libsay` is added to your shell or project, you will have access many new commands.

The main command is `say`:
* `say` will parse text from either a string, from the pipe, or from a variable. And, then it will conditionally apply effects and colours according to keywords located in the beginning of your strings.

## Install
1. Simply download `libsay` and put it to any accessible directory.
2. Then, load the library with `source /path/to/libsay`.
3. Now you are ready to `say`!

Check the "Install Documentation" for more details.

## Examples
### In the shell
#### Printing a string.
##### From the "command line":
```bash
say "Hello There!"
```

![image](https://user-images.githubusercontent.com/6201512/191566233-ee22d68b-663f-4a8d-8bef-35a61c38e2fb.png)

##### From a variable:
```bash
~ $ my_var="Text from a variable."
~ $ say "$my_var"
```

![image](https://user-images.githubusercontent.com/6201512/191568200-a15554ed-35e7-4a63-ace3-a4e5227c1859.png)


#### Coloured output.
```bash
~ $ say --colour light_cyan "Bright Cyan is Nice"
```

![image](https://user-images.githubusercontent.com/6201512/191566526-0f50e190-8547-494c-be7b-6a417541aee0.png)

#### Different line styles.
```bash
~ $ style=boxsingleline say "Single line box decoration."
```

![image](https://user-images.githubusercontent.com/6201512/191568296-4852b42f-40f9-4f6d-a47c-11bf11c10a64.png)

#### Multi line options.
##### Using `EOF`:
```bash
~ $ say << EOF
> Hello There.
> Multiple Lines!
> EOF
```

![image](https://user-images.githubusercontent.com/6201512/191566938-80f1d0b0-12ac-4a26-85ce-04dab612b78e.png)

##### Using double quotes:
```bash
~ $ say "Hello There.
> Multiple Lines!"
```

![image](https://user-images.githubusercontent.com/6201512/191566938-80f1d0b0-12ac-4a26-85ce-04dab612b78e.png)

## Documentation
* Installation
* Usage
* Commands

## License
* `libsay` is free to use personally and commercially, you are allowed to modify it as much as you want. 
* It is licensed under GPL 3.
* Feel free to add it to your project!
* As long as you don't change the heading of the library and it's files, maintaining the original author and license.

## tag cloud
`#libsay`, `#shell-script`, `#posix`, `#Linux`, `#parse text`, `#say`,