# Advanced Angular Workshop - exercises and walkthroughs

**with Andrei Antal (contact me at: [antal.a.andrei@gmail.com](mailto:antal.a.andrei@gmail.com))**

The starter project we’re going to use was created using the [Angular CLI](https://cli.angular.io/). This tool allows us to quickly scaffold an Angular project that’s ready to build upon. The sample project uses `Angular 18`.

## 1. Environment

Make sure you have Node installed on your machine (`Node` version >= `20` and `npm` >= `10`).
If not, install node and follow the instructions from [their homepage](https://nodejs.org/en/download/) and make sure you choose the version corresponding to you machine.

## 2. Installing the Angular CLI

Open your terminal/command prompt application and install the Angular CLI globally because it will allow us to access the `ng` command from anywhere.

- Run the following command:

```
npm install -g @angular/cli
```

To check if the tool installed correctly, type in the following command to output the version:

```
ng --version
```

## 3. Get the code and install the dependencies

Navigate to your work folder and clone the git repository.

- Run the following command

```
git clone https://github.com/andrei-antal/db_adv_ws.git
```

- Navigate to the project folder

```
cd db_adv_ws
```

- After you've navigated to the project folder, install project dependencies using the following command:

```
npm install
```

- If the installation terminated without errors, you can now start the application by running the following command:

```
ng serve
```

This will start a local development server with live reload options (Every time you change the code and save a file, the app will automatically restart). 

- Also we need to start the local movies server (that uses [json-server](https://github.com/typicode/json-server)) running this command (in another terminal):

```
npm run server
```

Open the browser and navigate to the following address: [http://localhost:4200](http://localhost:4200). If you see the following start page, congratulations, you’re all set!

[[/images/image_0_0.png]]

### RESOURCES

[Angular CLI documentation](https://angular.io/cli)

### SLIDES 

- [Standalone](https://slides.com/andreiantal/ng-advanced-2023/)
- [Pipes and Directives](https://drive.google.com/file/d/1LZl3ebos-uiuf04JgJuw4d1lcOhDh67u/)
- [Forms](https://drive.google.com/file/d/1F26649cdSsaxNswOXE-y4sXLYLqyARyH/view)
- [RxJS](https://slides.com/andreiantal/advanced-observable-patterns-in-angular-apps-with-rxjs)
- [Ngrx](https://slides.com/andreiantal/ng-ngrx/)
- [Testing](https://slides.com/andreiantal/ng-unit-test/)

### WORKSHOP CONTENTS
- [1. Standalone Components](https://github.com/andrei-antal/db_adv_ws/wiki/1.-Standalone-Components)
- [2. New control flow](https://github.com/andrei-antal/db_adv_ws/wiki/2.-New-control-flow)
- [3. Signals](https://github.com/andrei-antal/db_adv_ws/wiki/3.-Signals)
- [4. Pipes and Directives](https://github.com/andrei-antal/db_adv_ws/wiki/4.-Pipes-and-Directives)
- [5. Forms](https://github.com/andrei-antal/db_adv_ws/wiki/5.-Forms)
- [6. RxJS and Observables](https://github.com/andrei-antal/db_adv_ws/wiki/6.-RxJS-and-Observables)
- [7. Authentication - Http & routing](https://github.com/andrei-antal/db_adv_ws/wiki/7.-Authentication)
- [8. Ngrx and State Management](https://github.com/andrei-antal/db_adv_ws/wiki/8.-Ngrx-and-State-Management)


