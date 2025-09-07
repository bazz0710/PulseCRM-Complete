# PulseCRM-Complete

## Description
PulseCRM-Complete is a comprehensive customer relationship management system designed to streamline your business processes and enhance customer interaction. This system provides a user-friendly interface and a variety of features to help you manage your customer relationships effectively.

## Installation Instructions

### Prerequisites
Before installing PulseCRM-Complete, ensure you have the following:
- A one.com hosting account.
- Access to the one.com File Manager.

### Step-by-Step Installation Guide for One.com Hosting (Without SSH Access)

1. **Download PulseCRM-Complete**:
   - Go to the GitHub repository [bazz0710/PulseCRM-Complete](https://github.com/bazz0710/PulseCRM-Complete).
   - Click on the green "Code" button and select "Download ZIP".
   - Extract the downloaded ZIP file on your local machine.

2. **Upload Files to One.com**:
   - Log in to your one.com control panel.
   - Navigate to the "File Manager".
   - Open the `www` directory (this is your web root).
   - Upload all extracted files and folders from the `PulseCRM-Complete` directory to the `www` directory.

3. **Create a Database**:
   - In the one.com control panel, go to "Database".
   - Create a new MySQL database. Take note of the database name, username, and password, as you will need them later.

4. **Configure Database Settings**:
   - In the `www` directory, locate the configuration file (usually named `config.php` or similar).
   - Open the configuration file in the File Manager or download it, edit it locally, and re-upload.
   - Set the database name, username, and password according to the database you created in the previous step.

5. **Set Permissions**:
   - Ensure that the necessary folders (like `uploads` or `cache`) have the correct permissions. You might need to set them to 755 or 775, depending on your requirements.

6. **Access the Application**:
   - Open your web browser and go to your domain (e.g., `http://yourdomain.com`).
   - Follow any additional installation instructions that may appear on the screen.

## Usage
Once installed, you can log in to PulseCRM-Complete using the credentials provided during the setup. Explore the dashboard and familiarize yourself with the features available for managing customer relationships.

## Contributing
We welcome contributions! Please feel free to submit a pull request or open an issue if you have suggestions or improvements.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact Information
For questions or support, please reach out to the repository owner at [bazz0710](https://github.com/bazz0710).