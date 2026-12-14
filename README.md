# Assignmet-j.s-1-2-3


// // var city = "karachi"

// // var inputUser = prompt("Enter the city name ")
// // if (city = "karachi"){
// //     console.log("Welcome to city of light ");
    
// // }



// name 
// Sub 
// total 
// perc 
// grade 


var stu_name = prompt("Enter your name", "User")
var Maths = +prompt("Enter your maths masks")
var Urdu = +prompt("Enter your urdu masks")
var chemistry = +prompt("Enter your chemistry masks")
var english = +prompt("Enter your english masks")
var cs = +prompt("Enter your cs masks")
var total = Maths + Urdu + chemistry + english + cs 


var perc = (total /= 500) * 100 .toFixed(2) 
var grade;

if (perc >= 80){
    grade = "A+"
}
else if (perc >= 70){
    grade = "A"
}
else if (perc >= 60){
    grade = "B"
}
else if (perc >= 50){
    grade = "C"
}
else if (perc >= 40){
    grade = "D"
}
else{
    grade = "F"
}

document.write(`
    <table border="" width"70%">
        <tr>
          <td> NAME</td>
          <td> Maths</td>
          <td> Urdu</td>
          <td> Chemistry</td>
          <td> English</td>
          <td> Computer</td>
          <td> Total</td>
          <td> Percentage</td>
          <td> Grade</td>
        </tr>
        <tr>
          <td>${stu_name}</td> 
          <td>${Maths}</td> 
          <td>${Urdu}</td> 
          <td>${chemistry}</td> 
          <td>${english}</td> 
          <td>${cs}</td> 
          <td>${total}</td> 
          <td>${perc}</td> 
          <td>${grade}</td> 
        </tr>
    
    
    </table>
    
    
    

    
    
    
    `

)


// var female = prompt("Enter your gender1")
// if (gender == "female"){
//      console.log("good morning ma'am")
// }

// else(
//     console.log("invalid your gender")
// )

// var color = prompt("Enter traffic signal color:");

// if (color.toLowerCase() === "red") {
//     console.log("Stop!");
// }
// else if (color.toLowerCase() === "yellow") {
//     console.log("Wait!");
// }
// else if (color.toLowerCase() === "green") {
//     console.log("Go!");
// }
// else {
//     console.log("Invalid traffic signal color");
// }

// var fuel = +prompt("enter remaining your fuel litres ")

// if(fuel < 0.25){
//     console.log("please refeel the fuel in car");
    
// }

// else{

//     console.log("fuel is enough");
    
// }



var a = 4;

if (++a === 5) {
    alert("given condition for variable a is true");
}

// b.
var b = 82;

if (b++ === 83) {
    alert("given condition for variable b is true");
}

// c.
var c = 12;

if (c++ === 13) {
    alert("condition 1 is true");
}

if (c === 13) {
    alert("condition 2 is true");
}

if (++c < 14) {
    alert("condition 3 is true");
}

if (c === 14) {
    alert("condition 4 is true");
}

// d.
var materialCost = 20000;
var laborCost = 2000;

var totalCost = materialCost + laborCost;

if (totalCost === laborCost + materialCost) {
    alert("The cost equals");
}

// e.
if (true) {
    alert("True");
}

if (false) {
    alert("False");
}


var subject1 = Number(prompt("Enter marks of Subject 1:"));
var subject2 = Number(prompt("Enter marks of Subject 2:"));
var subject3 = Number(prompt("Enter marks of Subject 3:"));

var totalMarks = Number(prompt("Enter Total Marks:"));

var obtainedMarks = subject1 + subject2 + subject3;

var percentage = (obtainedMarks / totalMarks) * 100;

var grade;
var remarks;

if (percentage >= 80) {
    grade = "A-one";
    remarks = "Excellent";
}
else if (percentage >= 70) {
    grade = "A";
    remarks = "Good";
}
else if (percentage >= 60) {
    grade = "B";
    remarks = "You need to improve";
}
else {
    grade = "Fail";
    remarks = "Sorry";
}

document.write("<h1>Marks Sheet</h1>");
document.write("<h2>Total Marks: " + totalMarks + "</h2>");
document.write("<h2>Marks Obtained: " + obtainedMarks + "</h2>");
document.write("<h2>Percentage: " + percentage.toFixed(2) + "%</h2>");
document.write("<h2>Grade: " + grade + "</h2>");
document.write("<h2>Remarks: " + remarks + "</h2>");



var num1 = Number(prompt("Enter first number:"));

var num2 = Number(prompt("Enter second number:"));

var operation = prompt("Enter operation (+, -, *, /, %):");

var result;

if (operation === "+") {
    result = num1 + num2;
}
else if (operation === "-") {
    result = num1 - num2;
}
else if (operation === "*") {
    result = num1 * num2;
}
else if (operation === "/") {
    result = num1 / num2;
}
else if (operation === "%") {
    result = num1 % num2;
}
else {
    alert("Invalid operation");
}

if (result !== undefined) {
    alert("Calculated Result: " + result);
}





// Question 7: Guess Game

var secretNumber = 7;

var guess = Number(prompt("Guess the secret number (1 to 10):"));

if (guess === secretNumber) {
    alert("Bingo! Correct answer");
}
else if (guess + 1 === secretNumber) {
    alert("Close enough to the correct answer");
}


// Question 8: Divisible by 3

var number = Number(prompt("Enter a number:"));

if (number % 3 === 0) {
    alert("The number is divisible by 3");
}
else {
    alert("The number is not divisible by 3");
}


// Question 9: Even or Odd

var num = Number(prompt("Enter a number:"));

if (num % 2 === 0) {
    alert("The number is Even");
}
else {
    alert("The number is Odd");
}


// Question 10: Temperature

var T = Number(prompt("Enter temperature:"));

if (T > 40) {
    alert("It is too hot outside.");
}
else if (T > 30) {
    alert("The Weather today is Normal.");
}
else if (T > 20) {
    alert("Today's Weather is cool.");
}
else if (T > 10) {
    alert("OMG! Today's weather is so Cool.");
}


// Question 11: Calculator

var num1 = Number(prompt("Enter first number:"));

var num2 = Number(prompt("Enter second number:"));

var operation = prompt("Enter operation (+, -, *, /, %):");

var result;

if (operation === "+") {
    result = num1 + num2;
}
else if (operation === "-") {
    result = num1 - num2;
}
else if (operation === "*") {
    result = num1 * num2;
}
else if (operation === "/") {
    result = num1 / num2;
}
else if (operation === "%") {
    result = num1 % num2;
}
else {
    alert("Invalid operation");
}

if (result !== undefined) {
    alert("Calculated Result: " + result);
}



var greeting;
var hour = 13;

if (hour < 18) {
    greeting = "Good day";
}
else {
    greeting = "Good evening";
}

alert(greeting);


var time = Number(prompt("Enter time in 24 hours format:"));

if (time >= 0 && time < 1200) {
    alert("Good morning!");
}
else if (time >= 1200 && time < 1700) {
    alert("Good afternoon!");
}
else if (time >= 1700 && time < 2100) {
    alert("Good evening!");
}
else if (time >= 2100 && time <= 2359) {
    alert("Good night!");
}
else {
    alert("Invalid time!");
}




// Question 1: Empty Array using Literal Notation

var studentNames = [];


// Question 2: Empty Array using Object Notation

var studentNames2 = new Array();


// Question 3: Strings Array

var stringsArray = ["Ali", "Ahmed", "Usman", "Hamza"];


// Question 4: Numbers Array

var numbersArray = [10, 20, 30, 40, 50];


// Question 5: Boolean Array

var booleanArray = [true, false, true, false];


// Question 6: Mixed Array

var mixedArray = ["Ali", 25, true, 50, "Pakistan"];


// Question 7: Education Qualifications Array

var qualifications = [
    "SSC",
    "HSC",
    "BCS",
    "BS",
    "BCOM",
    "MS",
    "M. Phil.",
    "PhD"
];

document.write("<h2>Qualifications:</h2>");

for (var i = 0; i < qualifications.length; i++) {
    document.write((i + 1) + ") " + qualifications[i] + "<br>");
}
 




// Question 8: Student Names, Scores and Percentage

var students = ["Michael", "John", "Tony"];

var scores = [320, 230, 480];

var totalMarks = 500;

for (var i = 0; i < students.length; i++) {

    var percentage = (scores[i] / totalMarks) * 100;

    document.write(
        "Score of " + students[i] +
        " is " + scores[i] +
        ". Percentage: " + percentage + "%<br>"
    );
}


// Question 9: Colors Array

var colors = ["Red", "Green", "Blue"];


// Display Original Array

document.write("<h2>Colors Array:</h2>");
document.write(colors + "<br><br>");


// a. Add color at the beginning

var colorStart = prompt("Enter a color to add at the beginning:");

colors.unshift(colorStart);

document.write("After Adding at Beginning: " + colors + "<br><br>");


// b. Add color at the end

var colorEnd = prompt("Enter a color to add at the end:");

colors.push(colorEnd);

document.write("After Adding at End: " + colors + "<br><br>");


// c. Add two more colors at the beginning

var color1 = prompt("Enter first color:");
var color2 = prompt("Enter second color:");

colors.unshift(color1, color2);

document.write("After Adding Two Colors: " + colors + "<br><br>");


// d. Delete the first color

colors.shift();

document.write("After Deleting First Color: " + colors + "<br><br>");


// e. Delete the last color

colors.pop();

document.write("After Deleting Last Color: " + colors + "<br><br>");


// f. Add color at desired index

var index = Number(prompt("Enter index to add color:"));

var newColor = prompt("Enter color name:");

colors.splice(index, 0, newColor);

document.write("After Adding Color at Index: " + colors + "<br><br>");


// g. Delete colors from desired index

var deleteIndex = Number(prompt("Enter index to delete colors:"));

var deleteCount = Number(prompt("How many colors do you want to delete?"));

colors.splice(deleteIndex, deleteCount);

document.write("After Deleting Colors: " + colors);





