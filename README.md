<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>합격자 발표</title>
  <style>
    body {
      margin: 0;
      font-family: "Noto Sans KR", Arial, sans-serif;
      background-color: #f4f6f8;
      color: #333;
    }

    /* 헤더 */
    header {
      background-color: #0b2a4a;
      color: white;
      padding: 18px 20px;
    }

    header h1 {
      margin: 0;
      font-size: 20px;
      font-weight: 500;
    }

    header p {
      margin: 4px 0 0;
      font-size: 13px;
      opacity: 0.9;
    }

    /* 메인 */
    main {
      max-width: 720px;
      margin: 40px auto;
      padding: 0 16px;
    }

    .notice {
      background: white;
      border: 1px solid #dcdcdc;
      padding: 25px;
    }

    .notice h2 {
      margin-top: 0;
      font-size: 18px;
      border-bottom: 2px solid #0b2a4a;
      padding-bottom: 10px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    th, td {
      border: 1px solid #dcdcdc;
      padding: 12px;
      font-size: 14px;
    }

    th {
      background-color: #f1f3f5;
      text-align: left;
      width: 30%;
    }

    input {
      width: 100%;
      padding: 8px;
      font-size: 14px;
    }

    button {
      margin-top: 20px;
      padding: 12px 20px;
      background-color: #0b2a4a;
      color: white;
      border: none;
      cursor: pointer;
      font-size: 15px;
    }

    button:hover {
      background-color: #143c68;
    }

    .result {
      margin-top: 25px;
      padding: 20px;
      background-color: #f8fff9;
      border: 1px solid #a9d8b3;
      color: #1e7f3a;
      font-size: 16px;
      font-weight: bold;
      display: none;
    }

    footer {
      margin-top: 60px;
      text-align: center;
      font-size: 12px;
      color: #777;
    }
  </style>
</head>
<body>

<header>
  <h1>합격자 발표</h1>
  <p>국가시험 합격 여부 조회</p>
</header>

<main>
  <div class="notice">
    <h2>합격자 조회</h2>

    <table>
      <tr>
        <th>성명</th>
        <td><input type="text" placeholder="이름 입력"></td>
      </tr>
      <tr>
        <th>생년월일</th>
        <td><input type="text" placeholder="YYYYMMDD"></td>
      </tr>
    </table>

    <button onclick="showResult()">조회</button>

    <div class="result" id="result">
      🎉 귀하는 해당 국가시험에 <strong>합격</strong>하였음을 알려드립니다.
    </div>
  </div>

  <footer>
    ※ 본 페이지는 개인용 예시 화면이며 실제 시험 결과와 무관합니다.
  </footer>
</main>

<script>
  function showResult() {
    document.getElementById("result").style.display = "block";
  }
</script>

</body>
</html>
