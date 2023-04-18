# body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
}

h1 {
  text-align: center;
}

form {
  display: flex;
  flex-direction: column;
  align-items: center;
}

label {
  margin: 10px 0;
}

input[type="text"], input[type="datetime-local"], button[type="submit"] {
  padding: 10px;
  border: none;
  border-radius: 5px;
  margin: 5px;
  width: 300px;
}

button[type="submit"] {
  background-color: #4CAF50;
  color: white;
  cursor: pointer;
}

button[type="submit"]:hover {
  background-color: #3e8e41;
}

ul {
  list-style: none;
  padding: 0;
  margin: 10px 0;
}

li {
  background-color: #f2f2f2;
  padding: 10px;
  margin: 5px;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
