
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>ตรวจสอบสถานะการส่งงาน บดินทรเดชา (สิงห์ สิงหเสนี) ๒</title>
    <style>
        body {
            font-family: 'Sarabun', sans-serif;
            background: #f3f3f3;
            margin: 0;
            padding: 0;
        }
        .container {
            max-width: 500px;
            margin: 40px auto;
            background: #fff;
            padding: 28px 32px;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.10);
        }
        h1 {
            text-align: center;
            color: #183059;
            margin-bottom: 24px;
        }
        #studentStatus {
            margin-top: 24px;
            display: none;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 14px;
        }
        th, td {
            border-bottom: 1px solid #eee;
            padding: 8px;
            text-align: left;
        }
        th {
            background: #e8eaf6;
        }
        tr:last-child td {
            border-bottom: none;
        }
        .score {
            font-weight: bold;
            color: #1fb06e;
        }
        .not-submitted {
            color: #d30d4b;
        }
        .submitted {
            color: #009688;
        }
        .search-box {
            display: flex;
            gap: 8px;
        }
        @media (max-width: 600px) {
            .container { padding: 12px 8px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>ระบบตรวจสอบสถานะการส่งงาน<br>วิชาสังคมศึกษา</h1>
        <div class="search-box">
            <input type="text" id="studentName" placeholder="กรอกชื่อนักเรียน">
            <button onclick="checkStatus()">ตรวจสอบ</button>
        </div>
        <div id="studentStatus">
            <h3>ผลการตรวจสอบของ <span id="showName"></span></h3>
            <table>
                <thead>
                    <tr>
                        <th>งาน</th>
                        <th>สถานะ</th>
                        <th>คะแนน</th>
                    </tr>
                </thead>
                <tbody id="workList">
                </tbody>
            </table>
        </div>
    </div>
<script>
    // ตัวอย่างข้อมูลนักเรียน
    const students = [
        {
            name: "ณัฐวุฒิ ใจดี",
            works: [
                { task: "นิทรรศการ", status: "ส่งแล้ว", score: 9 },
                { task: "ใบงาน", status: "ยังไม่ได้ส่ง", score: "-" },
                { task: "งานคู่", status: "ส่งแล้ว", score: 8 },
            ]
        },
        {
            name: "สุนิสา พิมพ์ดี",
            works: [
                { task: "นิทรรศการ", status: "ส่งแล้ว", score: 10 },
                { task: "ใบงาน", status: "ส่งแล้ว", score: 9 },
                { task: "งานคู่", status: "ยังไม่ได้ส่ง", score: "-" },
            ]
        },
        {
            name: "ธีระชาติ แสนดี",
            works: [
                { task: "นิทรรศการ", status: "ยังไม่ได้ส่ง", score: "-" },
                { task: "ใบงาน", status: "ยังไม่ได้ส่ง", score: "-" },
                { task: "งานคู่", status: "ส่งแล้ว", score: 7 },
            ]
        }
    ];

    function checkStatus() {
        const nameInput = document.getElementById('studentName').value.trim();
        const student = students.find(s => s.name === nameInput);
        const statusDiv = document.getElementById('studentStatus');
        const showNameSpan = document.getElementById('showName');
        const workList = document.getElementById('workList');
        workList.innerHTML = '';

        if (student) {
            statusDiv.style.display = 'block';
            showNameSpan.textContent = student.name;
            student.works.forEach(work => {
                workList.innerHTML += `
                    <tr>
                        <td>${work.task}</td>
                        <td class="${work.status === 'ส่งแล้ว' ? 'submitted' : 'not-submitted'}">${work.status}</td>
                        <td class="score">${work.score}</td>
                    </tr>
                `;
            });
        } else {
            statusDiv.style.display = 'block';
            showNameSpan.textContent = nameInput;
            workList.innerHTML = `
                <tr><td colspan="3" style="text-align:center;color:#d30d4b;">ไม่พบข้อมูลนักเรียน</td></tr>
            `;
        }
    }
</script>
</body>
</html>
