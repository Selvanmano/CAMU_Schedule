# Ex08 CAMU Schedule using Bootstrap
## Date:11.12.2026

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
```
<html>
    <head>
        <title> My schedule</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>
            
                <h1>My daily routine -- selvanmano.s(26000969)</h1>

        </center>
        <table  class="table table-dark ">
          
            <tr class="bg-danger">
                <th >DAY/TIME</th>
                <th >MONDAY</th>
                <th >TUESDAY</th>
                <th >WEDNESDAY</th>
                <th >THURSDAY</th>
                <th >FRIDAY</th>
                <th >SATURDAY</th>
            </tr>
           
        
            <tr class="bg-success">
                <td >8.00 -- 9.30</td>
                <td >MATHS</td>
                <td >FREE SLOT</td>
                <td >MATHS</td>
                <td >ENGLISH</td>
                <td >ENGLISH</td>
                <td >PYTHON</td>
            </tr>
            <tr class="bg-success">
                  <td >9.45 -- 11.15</td>
                  <td >EDM</td>  
                  <td >FWAD</td>
                  <td >FREE</td>
                  <td >EDM</td>
                  <td >FWAD</td>
                  <td >FREE</td>
            </tr>
            <tr class="bg-success"> 
                  <td >11.30 -- 12.15</td>
                  <td >mentor class</td>
                  <td >mentor class</td>
                  <td >mentor class</td>
                  <td >mentor class</td>
                  <td >mentor class</td>
                  <td >FREE</td>

            </tr>
            <tr class="bg-success">
                <td >12.15 -- 1.15</td>
                <td >lunch break</td>
                <td >lunch break</td>
                <td >lunch break</td>
                <td >lunch break</td>
                <td >lunch break</td>
                <td >FREE</td>
             </tr>
             <tr class="bg-success">
                <td >1.15 -- 2.45</td>
                <td >FWAD</td>
                <td >BEEE</td>
                <td >FREE</td>
                <td >FREE</td>
                <td >FREE</td>
                <td >FREE</td>

             </tr>
             <tr class="bg-success">
                <td >3.00 -- 4.30</td>
                <td >FREE</td>
                <td >FREE</td>
                <td >PYTHON</td>
                <td >FREE</td>
                <td >PYTHON</td>
                <td >FREE</td>
             </tr>
        
        
        </table>
        <br>
        <table class="table table-dark" >
          
            <tr class="bg-primary">
                <th >S.NO</th>
                <th >SUBJECT CODE</th>
                <th >SUBJECT NAME</th>
            </tr>
          
         
            <tr class="bg-success">
                <td >1</td>
                <td >19AI414</td>
                <td >Fundamental of web application(FWAD)</td>
            </tr>
            <tr class="bg-primary">
                  <td >2</td>
                  <td >19MA201</td>
                  <td >Calculus and matrix Algebra (maths)</td> 
            </tr>
            <tr  class="bg-success">
                 <td >3</td>
                 <td >19EE404</td>
                 <td >Basic Electical,Electronics and Measurement Engineering (BEEE)</td>

            </tr>
            <tr  class="bg-primary">
                  <td >4</td>
                  <td >19EN101</td>
                  <td >Communicative English(CE)</td> 
            </tr>
            <tr  class="bg-success">
                 <td >5</td>
                 <td >19AI301</td>
                 <td >Python</td>  
            </tr>
            <tr  class="bg-primary">
                 <td >6</td>
                 <td >19AI414</td>
                 <td >Engineering Design and Modelling(EDM)</td>  
            </tr>
          <tr  class="bg-success">
            <td > 7</td>
            <td > none</td>
            <td > MENTOR MEETING</td>
          </tr>
    </table>
    </body>
</html>
```


## OUTPUT:
![alt text](<Screenshot (155).png>)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
