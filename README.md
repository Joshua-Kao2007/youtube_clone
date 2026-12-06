# youtube_clone
Learning TypeScript

1. Typescript is a strictly typed language that a web browser can not read. A compiler translates TS code into JS code before runtime. (Build)
2. It is a superset of JS, strictly typed, and Object Oriented. 
3. Node.JS is the runtime environment that executes code, while TypeScript is the programming language developers write code in. 
4. npm install -g typescript. tsc --init creates a tsconfig.json specifying rootDir, outputDir needed for compiling. tsc path generates a JS file in the outputDir. 
5. Object Types: group and pass the data. 
let sports: string[];
let number: number = 6;
let name: string = "Josh";

Union Type
let joshua: str | number;

Type Alias:
type StringorNumber = string | number;
let myVariable : StringorNumber = 6;

Const:
Let can be reassigned anytime. Reassignment in Const is forbidden. 

Console
console.log("Hello World")

Enum
Numerical Enums
Strict contractual rule following
enum words {
    HELLO = 10,
    BYE = 50,
    MAYBE = 30
}
console.log(words.HELLO); //10
console.log(words[10]);  //HELLO reverse mapping

String enums
enum words {
    HELLO = "BAHHAHA",
    BYE = "HSHSH"
};

let word: words = words.HELLO;
console.log(word);

Alternative:
type VideoStatus = 
| "PENDING"
| "PROCESSING"
| "COMPLETED"
| "FAILED";
DOES NOT HOLD AT RUNTIME. TS doesn't enforce type contracts during runtime and you can't console.log anything. 

let status = VideoStatus = "PROCESSING";

Example: type Status = "PENDING" | "COMPLETED";

app.post("/video", (req, res) => {
    const status: Status = req.body.status;
});
enum Status {
    Pending = "PENDING",
    Completed = "COMPLETED"
}

app.post("/video", (req, res) => {
    const status: Status = req.body.status;
});
if (!Object.values(Status).includes(req.body.status)) {
    return res.status(400).send("Invalid status");
}



Literal Types
Numeric Literals
type num = 3 | 5;
let new_number: num = 3;

String Literals
type letter = "ab" | "cd";
let new_let: letter = "ab"

Tuples: cannot redeclare contractual structure but can reinitalize the tuple
let countries: [string, string, number];
countries = ["bang", "bang", 3];

Callback Function: Fn you pass as an argument into another to be called back inside that outer function

function getAverage(numbers: number[], callback: (value:number)=>void):void{
    ...
    callbacK(avg)
}


Generic Types
Initializing a Class


Definitions:
Cloud Storage: Authenticated users can upload videos to bucket. Triggers a message to the Pub/Sub. Message queue
pushes in to Cloud Run servers, which write metadata into Firestore about status of uploads. 
Functions produces signed URL to allow a user to upload into raw cloud bucket. Cloud Run calls functions. 
In cloud run, video processing workers use ffmpeg to convert videos into 360p. 

Dependencies:
npm init
Creates package.json and later package-lock.json
Mainly CLI scripts, package dependencies for run, package dev-dependecies

Docker
git clone xxx
npm i --> i means install
homebrew is package manager for operating system macOS while sudo apt is for Debian Linux
Package dependencies so same code works in another person's machine as well (environmental dependency containers)
Through docker images. 
Docker ps --> what do you have running
Docker ps -a --> all
docker rm xxx
docker stop xxx.
docker cp ./xxx .../app
docker cp jolly_heyrovsky:/app/processed-Joshua.mp4 ./ --> into local machine
DockerFile just copy from documentation
.dockerignore --> node_modules
.gitignore--> node_modules that is usually just bullshit
BANGGG...

Use ThunderClient for JSON metadata
<script src = "app/js/index.js" type = "module"> remember that
import { 
  uploadProcessedVideo,
  downloadRawVideo,
  deleteRawVideo,
  deleteProcessedVideo,
  convertVideo,
  setupDirectories
} from './storage'; and export and local functions

Pay attention Ports
A Promise is an object representing the eventual result of an asynchronous operation.
await --> so that server can work on other stuff while processing. But next statement in same module won't be executed (same function)
Promise --> Promise for the outcome of an async await function. Can be Resolve or Reject. 

Dependent vs Independent Operations
Remember to not do it during .forEach all statements. 

gh auth login
gh auth status
gh auth switch --user Joshua-Kao2007

git config user.name
git config user.email
git log -1
git commit --amend --reset-author --no-edit 
