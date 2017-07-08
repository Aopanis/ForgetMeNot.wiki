# Permissions Helper #  
The permissions helper class provides utility functions to help a developer request permissions from the user in a more uniform and simple manner.  

## Setup ##  
Permissions helper utility functions should be utilized within an activity class. In order to setup the activity for use with the permissions helper, the Activity should have two static final fields, a unique request code and an array of permissions that should be requested.  

    private static final int requestCode = 100;
    private static final Permission[] permissions = {
            Permission.PERMISSION_READ_EXTERNAL_STORAGE,
            /* any other permissions required by the activity... */ };  

## Implementation ##
In order to implement the permissions helper functions, an Activity should have a checkPermissions (or something similar) method that returns void that is called in the onCreate() method of the Activity.  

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


