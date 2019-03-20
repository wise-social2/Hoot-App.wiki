
- Make new basic activity named 'signup' or equivalent
- In the content_signup.xml file (under res/layout), create your view using the drag and drop widgets (ie EditText and Password for text boxes, button for sign up)
- Fill in the hint fields under Attributes which will show some text in the fields to suggest to the user what to fill in.
- Fill in the text field for button (ie "Sign up")
- Commit

To start Firebase connection
- Click the Tools menu
- Click the 'Connect to Firebase' button
- Follow the instructions for sign-up
- Add Firebase authentication for your app (automated)
- Go into your gradle build files (one in app and one in gradle) and update the versions for classpath and implementation dependencies (you will get an error on build if they're not correct)
- Under Main/Java, in your signup class file, create the private variables for your page objects, for example:
```
private EditText email;
private EditText password;
private Button signup;
```
- Declare an instance of Firebase auth:
```
private FirebaseAuth mAuth
```
- Within the onCreate method (already provided), set each of your variables as follows:
```
signup = findViewById(R.id.btnSignUp);
```
- Set up your button with a onClickListener to set up your connection with your database.

```
BTNsignup.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View v) {
           mAuth = FirebaseAuth.getInstance();

           mAuth.createUserWithEmailAndPassword(ETemail.getText().toString(), ETpassword.getText().toString())
                   .addOnCompleteListener(signup.this, new OnCompleteListener<AuthResult>() {
                       @Override
                       public void onComplete(@NonNull Task<AuthResult> task) {
                           if (task.isSuccessful()) {
                               Toast.makeText(signup.this, "Successful", Toast.LENGTH_SHORT).show();
                       } else {
                               Toast.makeText(signup.this, "Unsuccessful", Toast.LENGTH_SHORT).show();
                           }
                           };
                           });
       };
   });
```
- Run the app and check you are able to send sign-up data to firebase authentication (the code includes a flash message to indicate success or failure).
