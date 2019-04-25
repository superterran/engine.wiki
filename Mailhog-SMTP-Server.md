Mailhog is now enabled by default, and should be useful in catching emails that are sent from the Engine so that you don't end up spamming a client. 

## Usage

Add `SMTP_ENABLE=1` to your .env file, and run `engine up` to bring in new configuration.

Once upped, you can access with [http://mailhog.test/](http://mailhog.test/)

