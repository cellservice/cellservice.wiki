You can implement and attach listeners to be informed about event detection and event insertion.

## CDRListener
The CDRListener allows you to listen for the detection of the following event types:
* Call
* Text Message
* Data Session
* Location Update

See `CellService.java` for a usage example.

## CDRDatabaseInsertionListener
This listener informs you about the events and corresponding primary key id in the database table after insertion. This allows you to reference the ids in your own tables. To use it, do something along the lines of this:

    CDRDatabaseInsertionListener databaseListener = new CDRDatabaseInsertionListener() {
        @Override
        public void onCallRecordInserted(Call call, int primaryKey) {
            // Do something
        }

        @Override
        public void onTextMessageInserted(TextMessage textMessage, int primaryKey) {
            // Do something
        }

        @Override
        public void onHandoverInserted(Handover handover, int primaryKey) {
            // Do something
        }

        @Override
        public void onLocationUpdateInserted(LocationUpdate update, int primaryKey) {
            // Do something
        }

        @Override
        public void onDataSessionInserted(Data data, int primaryKey) {
            // Do something
        }

        @Override
        public void onCellInfoInserted(CellInfo cellInfo, int primaryKey) {
            // Do something
        }
    };

    GeoDatabaseHelper.getInstance(getApplicationContext()).addListener(databaseListener);

When you are done listening, remove the listener:

    GeoDatabaseHelper.getInstance(getApplicationContext()).removeListener(databaseListener);