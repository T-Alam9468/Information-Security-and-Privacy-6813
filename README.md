# Implementation of a Defensive Security System
Developed exploit cases against insecure reference monitors to analyze firmware integrity failures and denial-of-service vulnerabilities in IoT-style systems.


I implemented a defensive security system using the reference monitor functionality in Repy V2. The system was designed to protect files by maintaining two separate versions of each file: a backup copy (filename.a) and a writable copy (filename.b). The backup file always stored the last known valid version of the data, while all new writes were directed to the writable copy.

The security layer intercepted calls to ABopenfile(), readat(), writeat(), and close() without modifying the normal functionality of the RepyV2 API. When a file was opened with create=True, the monitor automatically created both the backup and writable files. All read operations were performed on the backup file, while all write operations were directed to the writable file.

Validation checks were only performed when close() was called. A file was considered valid only if its contents started with the character 'S' and ended with the character 'E'. If the writable copy met these requirements, the original file was updated with the new data. If the writable copy was invalid, the backup remained unchanged, ensuring the system could recover from incorrect or malicious writes.

The implementation focused on three major design goals: accuracy, efficiency, and security. The monitor allowed all normal operations to continue without errors or unnecessary restrictions, used minimal resources instead of storing entire files in memory, and prevented attackers from bypassing the security layer by directly modifying backup files or accessing invalid data. I also created test applications to verify valid and invalid write scenarios, backup recovery behavior, and attempts to bypass the monitor’s protections.
