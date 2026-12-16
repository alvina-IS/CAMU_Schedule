# Ex08 CAMU Schedule using Bootstrap
## Date: 27-11-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

bootstrap.html

```

<html>
<head>
	<title>Time Table</title>
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    
    <table class="table table-bordered"
      <caption><b>SLOT TIME TABLE - Alvina Sha - 26013515</b></caption>

    <tr class="bg-info">
        <th >Day/Time</th>
        <th >8:00 - 9:30</th>
        <th >9:45 - 11:15</th>
        <th >11:30 - 12:15</th>
        <th >12:15 - 1:00</th>
        <th >1:15 - 2:45</th>
        <th >3:00 - 4:30</th>
    </tr>

    <tr class="bg-warning">
        <td class="bg-info"><b>Monday</b></td>
        <td>FREE SLOT</td>
        <td >FWAD</td>
        <td colspan="4">FREE SLOT</td>
    </tr>

    <tr class="bg-warning">
        <td class="bg-info"><b>Tuesday</b></td>
        <td >FREE SLOT</td>
        <td >PYTHON</td>
        <td >LUNCH BREAK</td>
        <td >MM</td>
        <td >FWAD</td>
        <td >FREE SLOT</td>    
    </tr>

    <tr class="bg-warning" >
        <td class="bg-info" ><b>Wednesday</b></td>
        <td>FWAD</td>
        <td colspan="4">FREESLOT</td>
        <td >EDM</td>    
    </tr>

    <tr class="bg-warning" >
        <td  class="bg-info"> <b>Thursday</b> </td>
        <td >MATH</td>
        <td >PYTHON</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td>EDM</td>
        <td>FREE SLOT</td>
  
    </tr >

        <tr class="bg-warning">
        <td class="bg-info" ><b>Friday</b></td>
        <td >CLC</td>
        <td >PYTHON</td>
        <td >MM</td>
        <td colspan="3" >FREE SLOT</td>
    </tr >
        <tr class="bg-warning" >
        <td class="bg-info" ><b>Saturday</b></td>
        <td>MATH</td>
        <td >CLC</td>
        <td>MM</td>
        <td>LUNCH BREAK</td>
        <td>BEEE</td>
        <td>FREE SLOT</td>

    </tr>
    </table>
<br>
<br>
    <table class="table table-bordered" >
    <tr class="bg-danger">
        <th >S.No</th>
        <th >Subject Code</th>
        <th >Subject Name</th>
    </tr>
    <tr class="success">
        <td>1.</td>
        <td >19AI301</td>
        <td >Python Programming (PYTHON)</td>
    </tr>
        <tr class="success">
        <td >2.</td>
        <td >19AI414</td>
        <td >Fundamental of Web Application Development (FWAD)</td>
    </tr>
        <tr class="success">
        <td >3.</td>
        <td >19MA201</td>
        <td >Calculus and Matrix Algebra (MATH)</td>
    </tr>
        <tr class="success">
        <td >4.</td>
        <td >19AI302</td>
        <td >Engineering Design and Modelling (EDM)</td>
    </tr >
        <tr class="success">
        <td >5.</td>
        <td >19CS418</td>
        <td >Cyber Law And Complaiance (CLC)</td>
    </tr>
        <tr class="success">
        <td >6.</td>
        <td >19EE305</td>
        <td >Basic Electric, Electronic and Measurement (BEEE)</td>
    </tr>
        <tr class="success">
        <td >7.</td>
        <td > - </td>
        <td >Mentor Meet(MM)</td>
    </tr>
    </table>
</body>
</html>

```

## OUTPUT:

Webpage:

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/3c095568-f62d-41c0-97f9-4982c5d8ff50" />

Server side:

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/26eda5aa-81ee-4315-807e-20916cd89eea" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
