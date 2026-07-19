# portfoilo
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio - Kritsadapha Dabutr</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif, 'ChulaCharasNew';
        }

        body {
            background-color: #f0f8ff;
            color: #333;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, #0056b3, #00aaff);
            color: white;
            padding: 40px 20px;
            text-align: center;
            border-bottom: 5px solid #ffcc00;
        }

        header h1 {
            margin-bottom: 10px;
            font-size: 2.5rem;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1100px;
            margin: 20px auto;
            padding: 20px;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
        }

        @media (min-width: 768px) {
            .grid {
                grid-template-columns: 1fr 2fr;
            }
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }

        .profile-img {
            width: 100%;
            max-width: 220px;
            border-radius: 10px;
            display: block;
            margin: 0 auto 20px auto;
            border: 4px solid #0056b3;
        }

        h2 {
            color: #0056b3;
            border-bottom: 2px solid #0056b3;
            padding-bottom: 8px;
            margin-bottom: 15px;
            font-size: 1.5rem;
        }

        h3 {
            color: #333;
            margin-top: 15px;
            margin-bottom: 5px;
        }

        .info-list {
            list-style: none;
        }

        .info-list li {
            padding: 8px 0;
            border-bottom: 1px solid #eee;
        }

        .info-list strong {
            color: #555;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: left;
        }

        th {
            background-color: #0056b3;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #f9f9f9;
        }

        .badge {
            background-color: #e6f2ff;
            color: #0056b3;
            padding: 3px 8px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .activity-item {
            border-left: 4px solid #00aaff;
            padding-left: 15px;
            margin-bottom: 20px;
        }

        .activity-date {
            font-size: 0.85rem;
            color: #777;
            font-style: italic;
        }
    </style>
</head>
<body>

    <header>
        <h1>แฟ้มสะสมผลงาน ประจำปี 2570</h1>
        <p>สมัคร: คณะทันตแพทยศาสตร์ หลักสูตรทันตแพทยศาสตรบัณฑิต มหาวิทยาลัยมหิดล</p>
        <p style="font-size: 1rem; margin-top: 5px; color: #ffcc00;">โครงการรับนักศึกษาแบบ Portfolio รอบ 1/1</p>
    </header>

    <div class="container">
        <div class="grid">
            
            <!-- คอลัมน์ซ้าย: ข้อมูลส่วนตัว -->
            <div>
                <div class="card">
                    <!-- สามารถใส่พาธรูปภาพจริงในช่อง src -->
                    <img src="profile.jpg" alt="นายกฤษฎาภา ดาบุตร" class="profile-img">
                    <h2>ข้อมูลผู้สมัคร</h2>
                    <ul class="info-list">
                        <li><strong>ชื่อ-สกุล:</strong> นายกฤษฎาภา ดาบุตร</li>
                        <li><strong>ชื่อภาษาอังกฤษ:</strong> Kritsadapha Dabutr</li>
                        <li><strong>เลขประจำตัวประชาชน:</strong> 1-7498-00460-83-9</li>
                        <li><strong>วันเกิด:</strong> 01/08/2008 (อายุ 17 ปี 11 เดือน)</li>
                        <li><strong>เพศ:</strong> ชาย</li>
                        <li><strong>ส่วนสูง/น้ำหนัก:</strong> 177 ซม. / 76.3 กก.</li>
                        <li><strong>อีเมล:</strong> kritsadaphadabutr@gmail.com</li>
                        <li><strong>เบอร์มือถือ:</strong> 064-9623227</li>
                    </ul>
                </div>

                <div class="card">
                    <h2>การศึกษา</h2>
                    <ul class="info-list">
                        <li><strong>โรงเรียน:</strong> กระทุ่มแบน (วิเศษสมุทคุณ)</li>
                        <li><strong>จังหวัด:</strong> สมุทรสาคร</li>
                        <li><strong>หลักสูตร:</strong> แกนกลาง (สามัญ)</li>
                        <li><strong>ปีการศึกษาที่จบ:</strong> 2569</li>
                        <li><strong>GPAX ตลอดหลักสูตร:</strong> <span class="badge" style="background-color: #fffae6; color: #b38600;">3.91</span></li>
                    </ul>
                </div>
            </div>

            <!-- คอลัมน์ขวา: ประวัติการเรียน ผลงาน และเรียงความ -->
            <div>
                <!-- เรียงความแรงบันดาลใจ -->
                <div class="card">
                    <h2>เรียงความ / เหตุผลในการสมัคร</h2>
                    <p style="text-indent: 40px; margin-bottom: 10px; text-align: justify;">
                        ข้าพเจ้าได้รับแรงบันดาลใจในการประกอบอาชีพทันตแพทย์จากประสบการณ์ในวัยเด็ก เมื่อครั้งเข้ารับการรักษาทางทันตกรรม แม้จะรู้สึกหวาดกลัว แต่ทันตแพทย์ผู้ดูแลได้มอบรอยยิ้มและลูกโป่งให้ ทำให้ความกลัวลดลงและเกิดความรู้สึกประทับใจอย่างยิ่ง เหตุการณ์นี้เป็นจุดเริ่มต้นที่ทำให้ข้าพเจ้ามีความสนใจในวิชาชีพทันตแพทย์
                    </p>
                    <p style="text-indent: 40px; margin-bottom: 10px; text-align: justify;">
                        จนกระทั่งชั้นมัธยมศึกษาปีที่ 5 ข้าพเจ้าได้รับโอกาสเข้าฝึกงาน ณ <strong>โรงพยาบาลสามพราน วัดไร่ขิง เป็นระยะเวลา 6 วัน</strong> โดยมีส่วนร่วมในกระบวนการทำงาน เช่น ช่วยหยิบอุปกรณ์ให้ทันตแพทย์ ล้างและบรรจุอุปกรณ์ทางการแพทย์ และจัดเตรียมเครื่องมือ ประสบการณ์ดังกล่าวทำให้ข้าพเจ้าเข้าใจถึงความสำคัญของความละเอียดรอบคอบ และการทำงานเป็นทีม
                    </p>
                    <p style="text-indent: 40px; text-align: justify;">
                        ข้าพเจ้ามีความมุ่งมั่นที่จะพัฒนาการรักษาทางทันตกรรมให้ประชาชนเข้าถึงได้ง่ายขึ้น ลดภาระค่าใช้จ่าย และสร้างรอยยิ้มที่มั่นใจให้แก่ผู้ป่วยทุกคน เพราะเชื่อว่ารอยยิ้มที่ดีสามารถสร้างคุณภาพชีวิตที่ดีขึ้นได้จริง
                    </p>
                </div>

                <!-- คะแนนเฉลยกลุ่มสาระ -->
                <div class="card">
                    <h2>ผลการเรียนเฉลี่ยรายกลุ่มสาระ (ม.ปลาย)</h2>
                    <table>
                        <thead>
                            <tr>
                                <th>กลุ่มสาระการเรียนรู้</th>
                                <th>หน่วยกิต</th>
                                <th>GPA</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr><td>คณิตศาสตร์</td><td>12.00</td><td><strong>4.00</strong></td></tr>
                            <tr><td>วิทยาศาสตร์และเทคโนโลยี</td><td>27.00</td><td><strong>3.92</strong></td></tr>
                            <tr><td>สุขศึกษาและพลศึกษา</td><td>4.00</td><td><strong>3.93</strong></td></tr>
                            <tr><td>ภาษาไทย</td><td>4.00</td><td>3.87</td></tr>
                            <tr><td>การงานอาชีพ</td><td>2.00</td><td>3.87</td></tr>
                            <tr><td>ภาษาต่างประเทศ</td><td>10.00</td><td>3.87</td></tr>
                            <tr><td>สังคมศึกษา ศาสนา และวัฒนธรรม</td><td>10.00</td><td>3.85</td></tr>
                            <tr><td>ศิลปะ</td><td>2.00</td><td>3.75</td></tr>
                        </tbody>
                    </table>
                </div>

                <!-- ผลงานและรางวัล -->
                <div class="card">
                    <h2>รางวัล / เกียรติบัตรเด่น</h2>
                    
                    <div class="activity-item">
                        <h3>นักเรียนผู้มีผลการเรียนดีเด่น ระดับเหรียญเงิน (GPAX 3.91)</h3>
                        <p class="activity-date">วันที่ได้รับ: 17 กรกฎาคม 2569 | งาน "วันเกียรติยศ" โรงเรียนกระทุ่มแบน "วิเศษสมุทคุณ"</p>
                    </div>

                    <div class="activity-item">
                        <h3>เข้าร่วมแข่งขันโครงการ RAMA Smoking Solution Pitching Contest 2025</h3>
                        <p class="activity-date">ช่วงเวลา: 28 ก.พ. - 5 เม.ย. 2568 | คณะแพทยศาสตร์โรงพยาบาลรามาธิบดี มหาวิทยาลัยมหิดล</p>
                        <p>ออกแบบโครงงาน <strong>"Sumoku" (บิสกิตแห่งสมุนไพร)</strong> ภายใต้หัวข้อ "การใช้บุหรี่ไฟฟ้า ไม่ใช่เรื่องปกติ" เพื่อมุ่งเน้นให้เยาวชนปรับเปลี่ยนพฤติกรรมมาบริโภคอาหารที่ปลอดภัย</p>
                    </div>

                    <div class="activity-item">
                        <h3>รองชนะเลิศอันดับ 1 E-Sport ROV</h3>
                        <p class="activity-date">วันที่ได้รับ: 4 ธันวาคม 2568 | การแข่งขันกีฬาภายในประจำปีการศึกษา 2568</p>
                    </div>
                </div>

                <!-- กิจกรรม/จิตอาสา -->
                <div class="card">
                    <h2>กิจกรรมและจิตอาสา</h2>
                    
                    <div class="activity-item">
                        <h3>การฝึกประสบการณ์วิชาชีพด้านทันตกรรม ณ โรงพยาบาลสามพราน</h3>
                        <p class="activity-date">ช่วงเวลา: 12-13 และ 16-19 มีนาคม 2569 (รวม 6 วัน)</p>
                        <p>เรียนรู้เกี่ยวกับการทำหัตถการฟัน, จัดเซ็ตเครื่องมือทำฟัน, วัดความดัน และการบันทึกข้อมูลการตรวจสุขภาพฟัน</p>
                    </div>

                    <div class="activity-item">
                        <h3>กิจกรรม รด.จิตอาสา เฉลิมพระเกียรติ</h3>
                        <p class="activity-date">วันที่เข้าร่วม: 28 กรกฎาคม 2568 | ณ ที่ทำการอำเภอกระทุ่มแบน</p>
                    </div>

                    <div class="activity-item">
                        <h3>ค่ายสะเต็มศึกษา (STEM Education Camp)</h3>
                        <p class="activity-date">ช่วงเวลา: 5 - 6 กันยายน 2568 | โรงเรียนกระทุ่มแบน "วิเศษสมุทคุณ"</p>
                        <p>ผ่านการอบรมเชิงปฏิบัติการทางด้านเคมีและฟิสิกส์เกี่ยวกับการเกิดปฏิกิริยาเคมีเพื่อสร้างพลังงานขับเคลื่อนยานพาหนะจำลอง</p>
                    </div>

                    <div class="activity-item">
                        <h3>จิตอาสาทำกระทง และช่วยงานวันวิทยาศาสตร์ (BINGOLOGY)</h3>
                        <p class="activity-date">ปี พ.ศ. 2567 - 2568</p>
                        <p>ร่วมทำกระทงเพื่อนำไปบริจาคแก่โบราณสถาน/วัด (วัดอ่างทอง และ วัดดอนไก่ดี) และช่วยจัดซุ้มกิจกรรมให้ความรู้ทางวิทยาศาสตร์ของโรงเรียน</p>
                    </div>
                </div>

            </div>
        </div>
    </div>

</body>
</html>
