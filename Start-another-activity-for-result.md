In `MainActivity` override method `onActivityResult`:
```java
        static final private int POINTS = 1;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
        }

        @Override
        protected void onActivityResult(int requestCode, int resultCode, Intent data) {
            super.onActivityResult(requestCode, resultCode, data);
            
            // check which activity returned the result
            if (requestCode == POINTS)
                if (resultCode == RESULT_OK) {
                    // get data from AddDartActivity (key, default result)
                    int score = data.getIntExtra("POINTS", 0);
                    isFinish = data.getBooleanExtra("FINISH", false);

                    // your code
                }
        }

        // your methods

        // start new AddDartActivity for result
        private void setPoints(int dart) {
            Intent intent = new Intent(MainActivity.this, AddDartActivity.class);
            startActivityForResult(intent, POINTS);
        }
```

In `AddDartActivity` get result:
```java
    public void addDartPoints(View view) {
        Intent answerIntent = new Intent();

        // put data for MainActivity (key, result)
        answerIntent.putExtra("FINISH", true);
        answerIntent.putExtra("POINTS", resultScore);

        setResult(RESULT_OK, answerIntent);
        finish();
    }
```