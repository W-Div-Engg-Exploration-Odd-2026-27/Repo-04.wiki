Desk Assistant Robot
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desk Assistance Robot Requirements</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f9f9f9;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            background-color: #ffffff;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        th, td {
            border: 1px solid #ccc;
            padding: 10px;
            text-align: left;
            font-size: 14px;
        }
        th {
            background-color: #d1e1f3;
            font-weight: bold;
        }
        tr:nth-child(even) td:nth-child(1), 
        tr:nth-child(even) td:nth-child(2) {
            background-color: #f2f2f2;
        }
        .center-col {
            text-align: center;
            width: 90px;
        }
        .header-obj { background-color: #b4c6e7; }
        .header-fun { background-color: #ffe599; }
        .header-con { background-color: #f4cccc; }
        
        .checkmark {
            display: inline-block;
            width: 18px;
            height: 18px;
            background-color: #228b22;
            color: white;
            border-radius: 3px;
            font-size: 12px;
            line-height: 18px;
            text-align: center;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <table>
        <thead>
            <tr>
                <th>Questions</th>
                <th>Answers</th>
                <th class="center-col header-obj">Objective</th>
                <th class="center-col header-fun">Function</th>
                <th class="center-col header-con">Constraint</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1. What is the primary purpose of the robot?</td>
                <td>Assist the user with quick tool delivery and desk management</td>
                <td class="center-col"><span class="checkmark">✓</span></td>
                <td class="center-col"></td>
                <td class="center-col"></td>
            </tr>
            <tr>
                <td>2. What can the robot deliver?</td>
                <td>Small tools, stationary, components, and other desk items</td>
                <td class="center-col"><span class="checkmark">✓</span></td>
                <td class="center-col"></td>
                <td class="center-col"></td>
            </tr>
            <tr>
                <td>3. How does the user request an item?</td>
                <td>The user can give a command using buttons or simple interface</td>
                <td class="center-col"></td>
                <td class="center-col"><span class="checkmark">✓</span></td>
                <td class="center-col"></td>
            </tr>
            <tr>
                <td>4. How does the robot move?</td>
                <td>It moves using motor driven wheels</td>
                <td class="center-col"></td>
                <td class="center-col"><span class="checkmark">✓</span></td>
                <td class="center-col"></td>
            </tr>
            <tr>
                <td>5. What is the maximum payload the robot can carry?</td>
                <td>Up to 500 grams</td>
                <td class="center-col"></td>
                <td class="center-col"><span class="checkmark">✓</span></td>
                <td class="center-col"></td>
            </tr>
            <tr>
                <td>6. What are the maximum physical dimensions of the robot?</td>
                <td>Footprint cannot exceed 200mmx200mmx15cm</td>
                <td class="center-col"></td>
                <td class="center-col"></td>
                <td class="center-col"><span class="checkmark">✓</span></td>
            </tr>
            <tr>
                <td>7. How does the robot detect obstacles?</td>
                <td>Ultrasonic sensors detect obstacles</td>
                <td class