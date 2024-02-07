# Installing MySQL Server on Ubuntu 22.04

The following steps guide you through the process of downloading and installing MySQL Server on Ubuntu 22.04. Ensure that you have administrative privileges before proceeding.

## Update and Upgrade

1. Open a terminal window and log into the system as a user with administrative privileges.

2. Check for any pending updates:

    ```bash
    sudo apt update
    ```

3. If there are pending updates, upgrade to the latest packages:

    ```bash
    sudo apt upgrade
    ```

    - You may encounter messages about additional disk space or other requirements during the upgrade. Type `Y` and press Enter to continue.

4. If a kernel upgrade occurs, reboot your system to reflect the changes.

5. Restart services with outdated libraries using the GUI screens provided.

## Download and Install MySQL Server

MySQL 8 is available in the default repositories for Ubuntu 22.04, making installation straightforward. Use the following command to install the MySQL server:

```bash
sudo apt install mysql-server
```
During the installation, you may be prompted with questions, such as whether to use additional disk space. Follow the prompts and monitor the progress.

# Verify MySQL Installation

After successfully installing MySQL, it's important to verify that the server is running as expected. Follow these steps:

1. Open a terminal window.

2. Check MySQL's running status using the following command:

    ```bash
    sudo service mysql status
    ```

3. You should see output indicating that MySQL is active and running. The output may look similar to the following:

    ```plaintext
    mysql.service - MySQL Community Server
      Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset:>
      Active: active (running) since Sat 2022-07-23 19:12:02 UTC; 1min 2s ago
      Process: 1583 ExecStartPre=/usr/share/mysql/mysql-systemd-start pre (code=e>
      Main PID: 1591 (mysqld)
      Status: "Server is operational"
        Tasks: 37 (limit: 1033)
      Memory: 356.5M
        CPU: 773ms
      CGroup: /system.slice/mysql.service
              └─1591 /usr/sbin/mysqld

        Jul 23 19:12:01 localhost systemd[1]: Starting MySQL Community Server...
        Jul 23 19:12:02 localhost systemd[1]: Started MySQL Community Server.
    ```

4. To exit the command prompt after viewing the information, type `q` and press Enter.

Congratulations! MySQL Server is now installed and running on your Ubuntu 22.04 system. You can proceed to use MySQL for your databases and applications.

# Configuring MySQL using Secure MySQL Installation

For a safer MySQL installation, it's recommended to use the `mysql_secure_installation` script to create a secure environment. Follow the steps below, ensuring additional precautions on Ubuntu:

1. Launch the MySQL prompt to change its configurations:

    ```bash
    sudo mysql
    ```

2. Change the root password by running the following command. Use single quotes for passwords:

    ```sql
    ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '<Password That Satisfies Password Policy to be Set in step 4>';
    ```

    After setting the password, you should see the output:

    ```plaintext
    Query OK, 0 rows affected (0.00 sec)
    ```

3. Exit from the MySQL prompt to return to the command prompt:

    ```sql
    exit
    ```

4. Launch the `mysql_secure_installation` utility. If prompted for the password, enter the password set in Step 2:

    ```bash
    sudo mysql_secure_installation
    ```

    Follow the prompts during the script execution:

    - Install VALIDATE PASSWORD COMPONENT: Type `Y` and press Enter.

        - Set the password validation policy (0 to 3, with 2 for strong passwords).

        - Enter a password matching the policy.

        - Confirm if you want to remove anonymous users (Type `Y`).

        - Confirm if you want to disallow remote logins (Press Enter to allow).

        - Decide whether to remove the test database (Type `Y` to remove or press Enter to keep).

        - Reload the privilege tables for changes to take effect (Type `Y` and press Enter).

5. To directly access MySQL from the command prompt using `sudo mysql`, first, login to MySQL as the root user:

    ```bash
    mysql -u root -p
    ```

    Enter the password when prompted to see the MySQL prompt.

6. Modify the root user to give access to `auth_socket` for direct login using `sudo mysql`:

    ```sql
    ALTER USER 'root'@'localhost' IDENTIFIED WITH auth_socket;
    ```

    You should see the output:

    ```plaintext
    Query OK, 0 rows affected (0.00 sec)
    ```

7. Type `exit` and press Enter to return to the command prompt with default MySQL access.

Congratulations! MySQL is now securely configured on your system.

# Creating a New User and Granting All Privileges in MySQL

To create a new user and grant all privileges in MySQL, follow these steps. Ensure you have appropriate administrative privileges to execute these commands.

1. **Login to MySQL:**

    Open a terminal or command prompt and enter the MySQL shell using a MySQL client. Provide the password for the existing MySQL user with administrative privileges.

    ```bash
    mysql -u your_admin_username -p
    ```

2. **Create a New User:**

    Replace 'user' and 'password' with your desired username and password.

    ```sql
    CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
    ```

    This command creates a new user named 'user' with the password 'password'.

3. **Grant All Privileges:**

    To grant all privileges to the user on all databases, use the following command:

    ```sql
    GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost' WITH GRANT OPTION;
    ```

    This command grants all privileges (SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, etc.) on all databases (*.*) to the user. The `WITH GRANT OPTION` allows the user to grant these privileges to other users.

4. **Flush Privileges:**

    After making changes to the user privileges, flush the privileges for the changes to take effect.

    ```sql
    FLUSH PRIVILEGES;
    ```

5. **Exit the MySQL Shell:**

    Finally, exit the MySQL shell.

    ```sql
    EXIT;
    ```

Now, the new user 'user' should be created with all privileges. Replace 'user' and 'password' with your preferred username and password. Consider using a secure password for enhanced security, avoiding default or easily guessable passwords.

