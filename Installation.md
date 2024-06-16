
This guide assumes you have Trunk Recorder with MQTT Status Plugin installed and sending messages to MQTT. For information on how to do that check the Trunk Recorder Github and MQTT Status Plugin Github.

## Step 1: Create a Virtual Environment

Navigate to the project directory:

    ```bash
    cd /home/user/icad_tr_mqtt_consumer
    ```

Create a virtual environment named `venv`:

    ```bash
    python3 -m venv venv
    ```

## Step 2: Activate the Virtual Environment

Activate the virtual environment:

    ```bash
    source venv/bin/activate
    ```

## Step 3: Install Required Packages

Install the required packages inside the virtual environment:

    ```bash
    pip install -r requirements.txt
    ```

## Step 4: Update and Install the Systemd Service File

Open the example service file located at `/home/user/icad_tr_mqtt_consumer/bin/icad_tr_mqtt_consumer.service` in a text editor:

    ```bash
    nano /home/user/icad_tr_mqtt_consumer/bin/icad_tr_mqtt_consumer.service
    ```

Update the paths and username as necessary. For example:

    ```ini
    [Unit]
    Description=iCAD Trunk Recorder MQTT Consumer

    [Service]
    Type=simple
    User=user
    Group=user
    ExecStart=/home/user/icad_tr_mqtt_consumer/venv/bin/python /home/user/icad_tr_mqtt_consumer/mqtt_consumer.py
    WorkingDirectory=/home/user/icad_tr_mqtt_consumer
    Restart=always
    RestartSec=30

    [Install]
    WantedBy=multi-user.target
    ```

Save the file and exit the text editor.

Copy the updated service file to the systemd directory:

    ```bash
    sudo cp /home/user/icad_tr_mqtt_consumer/bin/icad_tr_mqtt_consumer.service /etc/systemd/system/icad_tr_mqtt_consumer.service
    ```

Ensure the service file has the correct permissions:

    ```bash
    sudo chmod 644 /etc/systemd/system/icad_tr_mqtt_consumer.service
    ```

## Step 5: Reload and Enable the Systemd Service


Reload the systemd daemon to apply the changes:

    ```bash
    sudo systemctl daemon-reload
    ```

Start the service:

    ```bash
    sudo systemctl start icad_tr_mqtt_consumer.service
    ```

Enable the service to start on boot:

    ```bash
    sudo systemctl enable icad_tr_mqtt_consumer.service
    ```

## Step 6: Verify the Service

Check the status of the service to ensure it is running correctly:

    ```bash
    sudo systemctl status icad_tr_mqtt_consumer.service
    ```

That's it! Your `iCAD Trunk Recorder MQTT Consumer` service is now set up to use a Python virtual environment and is installed as a systemd service. It will try to run, but it will fail until you configure it properly. 