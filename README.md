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
```html
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

</head>

<body class="bg-light">

    <div class="bg-primary text-white text-center p-3">
        <h2>SLOT TIME TABLE</h2>
        <p>ARSHINI</p>
    </div>

    <div class="container mt-4 text-center">

        <img src="logo.png" class="img-fluid mb-3" width="400">

        <table class="table table-bordered table-striped table-hover">
            <caption class="fw-bold">Weekly Schedule</caption>

            <thead class="table-dark">
                <tr>
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>
                <tr class="table-warning">
                    <td>8-10</td>
                    <td>Python</td>
                    <td colspan="5">Engineering Design</td>
                </tr>

                <tr class="table-info">
                    <td>10-12</td>
                    <td>Calculus</td>
                    <td>English</td>
                    <td>Web Development</td>
                    <td>Python</td>
                    <td>Engineering Design</td>
                    <td>Calculus</td>
                </tr>

                <tr class="table-danger text-center">
                    <td>12-1</td>
                    <td colspan="6"><b>LUNCH BREAK</b></td>
                </tr>

                <tr class="table-primary">
                    <td>1-3</td>
                    <td>Web Development</td>
                    <td>Python</td>
                    <td>English</td>
                    <td>Calculus</td>
                    <td>Engineering Design</td>
                    <td>Viva Voce</td>
                </tr>

                <tr class="table-warning">
                    <td>3-5</td>
                    <td colspan="2">Viva Voce</td>
                    <td colspan="3">Python</td>
                    <td>English</td>
                </tr>
            </tbody>
        </table>

        <table class="table table-bordered mt-4">
            <thead class="table-secondary">
                <tr>
                    <th>S.NO</th>
                    <th>Subject Code</th>
                    <th>Subject Name</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1</td>
                    <td>19AI301</td>
                    <td>Python Programming</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modelling</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>Module Promotion</td>
                    <td>Programming Courses - Module Promotion - Viva Voce</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>19MA201</td>
                    <td>Calculus and Matrix Algebra</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>SH1101-19EN101</td>
                    <td>Communicative English</td>
                </tr>
            </tbody>
        </table>

    </div>

    <div class="bg-dark text-white text-center p-2 mt-4">
        <p>© 2026 Designed by Arshini</p>
    </div>

</body>
</html>
```

## OUTPUT:
<img width="1919" height="716" alt="Screenshot 2026-12-11 203101" src="https://github.com/user-attachments/assets/8672997f-13ab-4015-8e6a-baa97cfd1164" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
