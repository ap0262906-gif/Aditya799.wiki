Welcome to the Aditya799 wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Form</title> 
    <link rel="stylesheet" href="style.css"> 
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
       /* Your original CSS is kept here for completeness */
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background-color: #2193b0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Glassmorphism container */
.container {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 40px 50px;
  width: 380px;
}

h2 {
  text-align: center;
  color: #fff;
  margin-bottom: 25px;
  font-weight: 600;
  letter-spacing: 1px;
}

.input-group {
  margin-bottom: 15px;
}

label {
  color: #fff;
  display: block;
  margin-bottom: 5px;
  font-weight: 400;
}

input[type="text"],
input[type="password"],
select,
textarea {
  width: 100%;
  padding: 10px 12px;
  border: none;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.8);
  font-size: 14px;
  transition: 0.3s;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  background: #fff;
  box-shadow: 0 0 5px #a29bfe;
}

.gender-options,
.hobbies {
  display: flex;
  gap: 10px;
  color: #fff;
}

.gender-options label,
.hobbies label {
  font-weight: 300;
}

textarea {
  resize: none;
}

/* Buttons */
.buttons {
  text-align: center;
  margin-top: 20px;
}

button {
  background: linear-gradient(135deg, #43cea2, #185a9d);
  border: none;
  color: white;
  padding: 10px 20px;
  margin: 5px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 500;
  transition: transform 0.3s ease, background 0.3s ease;
}

button:hover {
  transform: scale(1.05);
  background: linear-gradient(135deg, #6dd5ed, #2193b0);
}

.reset-btn {
  background: linear-gradient(135deg, #ff5858, #f09819);
}

.reset-btn:hover {
  background: linear-gradient(135deg, #f7797d, #FBD786);
}

/* Responsive design */
@media (max-width: 480px) {
  .container {
    width: 90%;
    padding: 25px;
    
  }
  
}

    </style>
    
</head>
<body>
    
    <div class="container">
        <h2>Registration Form</h2>

        <form action="/submit-registration" method="post">
            
            <div class="input-group">
                <label for="studentNo">Student No:</label>
                <input type="text" name="studentNo" id="studentNo" required>
            </div>

            <div class="input-group">
                <label for="name">Name:</label>
                <input type="text" name="name" id="name" required>
            </div>

            <div class="input-group">
                <label>Gender:</label>
                <div class="gender-options">
                    <input type="radio" id="male" name="gender" value="male" required>
                    <label for="male">Male</label>
                  
                    <input type="radio" id="female" name="gender" value="female">
                    <label for="female">Female</label>
                </div>
            </div>

            <div class="input-group">
                <label for="password">Password:</label>
                <input type="password" name="password" id="password" required>
            </div>

            <div class="input-group">
                <label for="branch">Branch:</label>
                <select name="branch" id="branch" required>
                    <option value="" disabled selected>Select</option>
                    <option value="CG">CG</option>
                    <option value="UP">UP</option>
                    <option value="UK">UK</option>
                    <option value="MP">MP</option>
                </select>
            </div>
           

            <div class="input-group">
                <label>Hobbies:</label>
                <div class="hobbies">
                    <input type="checkbox" id="cricket" name="hobbies[]" value="cricket">
                    <label for="cricket">Playing Cricket</label>

                    <input type="checkbox" id="reading" name="hobbies[]" value="reading">
                    <label for="reading">Reading Books</label>
                </div>
            </div>

            <div class="input-group">
                <label for="address">Address:</label>
                <textarea name="address" id="address" rows="4"></textarea>
            </div>
            
            <div class="buttons">
                <button type="submit">Submit</button>
                <button type="reset" class="reset-btn">Reset</button>
            </div>

        </form>
    </div>

</body>
</html>