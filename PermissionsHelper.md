# Permissions Helper #  
The permissions helper class provides utility functions to help a developer request permissions from the user in a more uniform and simple manner.  

## Setup ##  
Permissions helper utility functions should be utilized within an activity class. In order to setup the activity for use with the permissions helper, the Activity should have two static final fields, a unique request code and an array of permissions that should be requested.  

    private static final int requestCode = 100;
    private static final Permission[] permissions = {
            Permission.PERMISSION_READ_EXTERNAL_STORAGE,
            /* any other permissions required by the activity... */ };  

## Implementation ##  
### Checking Permissions ###  
In order to implement the permissions helper functions, an Activity should have a checkPermissions (or something similar) method that returns void that is called in the onCreate method of the Activity.  

    public class SampleActivity extends Activity {
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            /* Initialization code... */

            // Check for permissions
            this.checkPermissions();

            /* Initialization code... */
        }
        
        private void checkPermissions() {
            /* Permissions code... */
        }
     }  

### Requesting Permissions ###  
The checkPermissions method should first check if the activity already has the permissions required by using the permission helper's HasPermissions method. If the activity has the permissions, the actions that rely on the permissions can proceed. Otherwise, the method should call the permission helper's RequestPermissions method in order to request the necessary permissions. The RequestPermissions function takes four parameters: a reference to the activity's layout (in order to display Snackbar messages), the unique request code, a reference to the activity itself, and the string array containing the requested permissions.

    private void checkPermissions() {
        if(!PermissionsHelper.HasPermissions(this, this.permissions)) {
            PermissionsHelper.RequestPermissions(this.findViewById(R.id.sampleActivity),
                    this.requestCode, this, this.permissions);
        }
        else {
            /* Perform actions that rely on permissions... */
        }
    }  

### Handling the Results of a Permissions Request ### 
Calling the RequestPermissions function will result in a callback method being called in the activity that requested the permissions. This callback method should handle the results of the permissions requests.

    @Override
    public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        if(requestCode == this.requestCode) {
            for (int i = 0; i < permissions.length; i++) {
                switch (permissions[i]) {
                    case Manifest.permission.READ_EXTERNAL_STORAGE:
                        if(grantResults[i] == PackageManager.PERMISSION_GRANTED) {
                            /* Perform actions that rely on the READ_EXTERNAL_STORAGE permission... */
                        }
                        break;
                }
            }
        }
    }