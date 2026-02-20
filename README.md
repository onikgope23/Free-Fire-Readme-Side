<!DOCTYPE html>
<html>
<head>
<style>
  body { background-color: #1a1a1a; color: gold; font-family: sans-serif; text-align: center; }
  .box { border: 2px solid gold; padding: 20px; width: 300px; margin: 50px auto; border-radius: 10px; }
  input { width: 80%; padding: 10px; margin: 10px 0; border-radius: 5px; border: none; }
  button { background-color: gold; color: black; padding: 10px 20px; border: none; font-weight: bold; cursor: pointer; }
</style>
</head>
<body>

<div class="box">
  <h2>REDEEM YOUR CODE</h2>
  <input type="text" id="code" placeholder="Enter 12/16 digit code">
  <br>
  <button onclick="showAlert()">CONFIRM</button>
</div>

<script>
  function showAlert() {
    var code = document.getElementById("code").value;
    if(code == "") {
      alert("Please enter a code!");
    } else {
      alert("Processing Code: " + code + "\nWait for 24 hours.");
    }
  }
</script>

</body>
</html>
