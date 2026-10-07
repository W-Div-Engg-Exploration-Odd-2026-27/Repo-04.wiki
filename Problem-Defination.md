Desk Assistant Robot
Absolutely. Here is a **GitHub-ready****`index.html`** that presents your robot requirements as a clean, responsive webpage with separate sections for **Objectives, Functions, and Constraints**.

:::writing{variant="standard" id="58321" title="GitHub-ready Robot Requirements HTML"}

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Desk Assistant Robot - Requirements</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: #f4f7fb;
            color: #1f2937;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, #2563eb, #1d4ed8);
            color: white;
            text-align: center;
            padding: 50px 20px;
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 40px auto;
        }

        .intro {
            background: white;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }

        .intro h2 {
            color: #1d4ed8;
            margin-bottom: 10px;
        }

        .table-container {
            background: white;
            border-radius: 12px;
            overflow-x: auto;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 800px;
        }

        th {
            background: #1e40af;
            color: white;
            padding: 15px;
            text-align: left;
        }

        td {
            padding: 14px 15px;
            border-bottom: 1px solid #e5e7eb;
            vertical-align: top;
        }

        tr:hover {
            background: #f8fafc;
        }

        .number {
            font-weight: bold;
            color: #1d4ed8;
            text-align: center;
        }

        .type {
            font-weight: bold;
            padding: 6px 10px;
            border-radius: 20px;
            display: inline-block;
            font-size: 0.85rem;
        }

        .objective {
            background: #dcfce7;
            color: #166534;
        }

        .function {
            background: #dbeafe;
            color: #1e40af;
        }

        .constraint {
            background: #fee2e2;
            color: #991b1b;
        }

        .summary {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }

        .card h3 {
            margin-bottom: 15px;
        }

        .card ul {
            padding-left: 20px;
        }

        .card li {
            margin-bottom: 8px;
        }

        .objective-card {
            border-top: 5px solid #22c55e;
        }

        .function-card {
            border-top: 5px solid #3b82f6;
        }

        .constraint-card {
            border-top: 5px solid #ef4444;
        }

        footer {
            text-align: center;
            padding: 30px 20px;
            margin-top: 50px;
            background: #111827;
            color: white;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2rem;
            }

            .summary {
                grid-template-columns: 1fr;
            }

            .container {
                width: 95%;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>Desk Assistant Robot</h1>
        <p>System Requirements & Design Specifications</p>
    </header>

    <main class="container">

        <section class="intro">
            <h2>Project Overview</h2>
            <p>
                The Desk Assistant Robot is designed to assist users by delivering
                small tools, stationery, components, and other desk items quickly
                across a standard desk surface.
            </p>
        </section>

        <section class="table-container">
            <table>
                <thead>
                    <tr>
                        <th>#</th>
                        <th>Requirement</th>
                        <th>Type</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <td class="number">1</td>
                        <td>
                            Assist the user with quick tool delivery and desk management.
                        </td>
                        <td>
                            <span class="type objective">Objective</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">2</td>
                        <td>
                            Deliver small tools, stationery, components, and other desk items.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">3</td>
                        <td>
                            Allow the user to request an item using buttons or a simple interface.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">4</td>
                        <td>
                            Move using motor-driven wheels.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">5</td>
                        <td>
                            Carry a maximum payload of <strong>500 grams</strong>.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">6</td>
                        <td>
                            Maximum physical dimensions must not exceed
                            <strong>20 cm × 20 cm × 15 cm</strong>.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">7</td>
                        <td>
                            Detect obstacles using ultrasonic sensors.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">8</td>
                        <td>
                            Detect desk boundaries and prevent falling using IR cliff sensors.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">9</td>
                        <td>
                            Operate continuously for a minimum of <strong>2 hours</strong>
                            on a single battery charge.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">10</td>
                        <td>
                            Deliver requested tools within <strong>10 seconds</strong>
                            across a standard desk surface.
                        </td>
                        <td>
                            <span class="type objective">Objective</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">11</td>
                        <td>
                            Operational noise must not exceed
                            <strong>45 dB at 1 meter</strong>.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">12</td>
                        <td>
                            Operate using a <strong>2S/3S Li-ion battery pack</strong>.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">13</td>
                        <td>
                            Recharge through a <strong>5V/2A USB-C port</strong>.
                        </td>
                        <td>
                            <span class="type function">Function</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">14</td>
                        <td>
                            Total empty robot weight must not exceed
                            <strong>1.5 kg</strong>.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">15</td>
                        <td>
                            Bill of materials cost must remain below
                            <strong>₹3,500</strong>.
                        </td>
                        <td>
                            <span class="type constraint">Constraint</span>
                        </td>
                    </tr>

                    <tr>
                        <td class="number">16</td>
                        <td>
                            Use a modular design so that worn wheels or the battery
                            can be replaced within <strong>5 minutes</strong>.
                        </td>
                        <td>
                            <span class="type objective">Objective</span>
                        </td>
                    </tr>

                </tbody>
            </table>
        </section>

        <section class="summary">

            <div class="card objective-card">
                <h3>🎯 Objectives</h3>
                <ul>
                    <li>Quick tool delivery</li>
                    <li>Obstacle and edge awareness</li>
                    <li>Delivery within 10 seconds</li>
                    <li>Easy maintenance</li>
                </ul>
            </div>

            <div class="card function-card">
                <h3>⚙️ Functions</h3>
                <ul>
                    <li>Deliver desk items</li>
                    <li>Accept user commands</li>
                    <li>Move using motor-driven wheels</li>
                    <li>Detect obstacles</li>
                    <li>Detect desk edges</li>
                    <li>Battery operation and charging</li>
                </ul>
            </div>

            <div class="card constraint-card">
                <h3>📏 Constraints</h3>
                <ul>
                    <li>Payload: 500 g maximum</li>
                    <li>Size: 20 × 20 × 15 cm maximum</li>
                    <li>Runtime: 2 hours minimum</li>
                    <li>Noise: 45 dB maximum</li>
                    <li>Weight: 1.5 kg maximum</li>
                    <li>Cost: ₹3,500 maximum</li>
                </ul>
            </div>

        </section>

    </main>

    <footer>
        <p>Desk Assistant Robot &copy; 2026</p>
        <p>System Requirements Specification</p>
    </footer>

</body>
</html>
```

:::

Save this as **`index.html`** in your GitHub repository. GitHub Pages can then use it as the main webpage.

I also classified **obstacle detection and cliff detection as functions**, since they describe actions the robot must perform.