## From rw01:

Shows that before configuration, log entries don't have an indication of the timezone or the year

<img width="484" height="111" alt="image" src="https://github.com/user-attachments/assets/19282583-76a3-46bb-8a79-6ebfa4456d0b" />

Fix this by commenting out this line in /etc/rsyslog.conf:

<img width="558" height="469" alt="image" src="https://github.com/user-attachments/assets/d48e192f-9870-4bc1-8e53-75da87f77be7" />

Shows increased fidelity as well as timezone/offset information on rw01

<img width="481" height="140" alt="image" src="https://github.com/user-attachments/assets/ba0fb331-747f-4ce6-a5f3-a2d0c07c0945" />

## From web01:

config file:

<img width="560" height="327" alt="image" src="https://github.com/user-attachments/assets/b9be8fc9-6223-4e32-b5fd-6694c0eb19ed" />

Increased fidelity as well as timezone/offset information for web01

<img width="562" height="104" alt="image" src="https://github.com/user-attachments/assets/c47b7dbd-cd51-44bc-bdc9-b7fb1f751d11" />

## From log01:

<img width="558" height="310" alt="image" src="https://github.com/user-attachments/assets/35ca84a3-0421-456d-9678-223d6f44a8e3" />

Increased fidelity as well as timezone/offset information for log01

<img width="559" height="143" alt="image" src="https://github.com/user-attachments/assets/2bedf246-0499-4dd4-bc8a-97ae90e8bae9" />
