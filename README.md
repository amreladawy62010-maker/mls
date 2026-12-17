<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MLS 1st sec November grades</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Times New Roman", Times, serif;
      background-color: #ffffff;
      color: #222222;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    /* Login Card */
    #login-screen {
      width: 100%;
      max-width: 420px;
      padding: 32px 24px;
      border: 1px solid #dddddd;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    }

    #login-screen h1 {
      font-size: 24px;
      margin-bottom: 10px;
      color: #111111;
    }

    #login-screen p {
      font-family: Arial, sans-serif;
      font-size: 14px;
      color: #555555;
      margin-bottom: 20px;
    }

    #national-id {
      width: 100%;
      padding: 12px 14px;
      font-size: 16px;
      border: 1px solid #bbbbbb;
      border-radius: 6px;
      text-align: center;
      margin-bottom: 12px;
      outline: none;
    }

    #national-id:focus {
      border-color: #333333;
    }

    #submit-btn {
      width: 100%;
      padding: 12px;
      font-family: Arial, sans-serif;
      font-size: 15px;
      font-weight: bold;
      color: #ffffff;
      background-color: #222222;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    #submit-btn:hover {
      background-color: #444444;
    }

    #error-msg {
      font-family: Arial, sans-serif;
      color: #cc0000;
      font-size: 14px;
      margin-top: 12px;
      display: none;
    }

    /* Grades Screen */
    #grades-screen {
      display: none;
      width: 100%;
      max-width: 700px;
      align-self: flex-start;
      padding: 10px 10px 40px;
    }

    #back-btn {
      font-family: Arial, sans-serif;
      font-size: 13px;
      padding: 6px 14px;
      margin-bottom: 24px;
      background-color: #f2f2f2;
      border: 1px solid #cccccc;
      border-radius: 5px;
      cursor: pointer;
      color: #333333;
    }

    .grade-line {
      font-family: "Times New Roman", Times, serif;
      font-size: 28px;
      line-height: 1.55;
      color: #333333;
      white-space: nowrap;
    }

    .arabic-name {
      direction: rtl;
      unicode-bidi: isolate;
      margin-left: 8px;
      font-family: "Times New Roman", "Arial", serif;
    }
  </style>
</head>
<body>

  <!-- Login Screen -->
  <div id="login-screen">
    <h1>MLS 1st sec November grades</h1>
    <p>من فضلك أدخل الرقم القومي لعرض الدرجات</p>
    <input
      type="text"
      id="national-id"
      placeholder="Enter National ID"
      inputmode="numeric"
    />
    <button id="submit-btn">عرض النتيجة / Show Grades</button>
    <div id="error-msg">الرقم القومي غير صحيح</div>
  </div>

  <!-- Grades Screen -->
  <div id="grades-screen">
    <button id="back-btn">← رجوع / Back</button>

    <div class="grade-line">Name <span class="arabic-name">عمرو محمد عبد الله</span></div>
    <div class="grade-line">National ID 31006161900075</div>
    <div class="grade-line">Class 1/E</div>
    <div class="grade-line">Arabic 15</div>
    <div class="grade-line">E.O.L 14.5</div>
    <div class="grade-line">Math. 15</div>
    <div class="grade-line">Integrated Science 15</div>
    <div class="grade-line">History 14</div>
    <div class="grade-line">Philosphy 13</div>
    <div class="grade-line">French 15</div>
    <div class="grade-line">Relegious Edu. 9.5</div>
    <div class="grade-line">Programming and Ai 12</div>
  </div>

  <script>
    const correctId = "31006161900075";
    const loginScreen = document.getElementById("login-screen");
    const gradesScreen = document.getElementById("grades-screen");
    const nationalIdInput = document.getElementById("national-id");
    const submitBtn = document.getElementById("submit-btn");
    const backBtn = document.getElementById("back-btn");
    const errorMsg = document.getElementById("error-msg");

    function checkId() {
      const value = nationalIdInput.value.trim();
      if (value === correctId) {
        errorMsg.style.display = "none";
        loginScreen.style.display = "none";
        gradesScreen.style.display = "block";
      } else {
        errorMsg.style.display = "block";
      }
    }

    submitBtn.addEventListener("click", checkId);
    nationalIdInput.addEventListener("keypress", function (e) {
      if (e.key === "Enter") {
        checkId();
      }
    });

    backBtn.addEventListener("click", function () {
      gradesScreen.style.display = "none";
      loginScreen.style.display = "block";
      nationalIdInput.value = "";
      errorMsg.style.display = "none";
    });
  </script>

</body>
</html>