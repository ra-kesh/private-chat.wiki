# Product Requirements Document (PRD) – Private Chat App

## Product Overview
A secure messaging and calling platform offering end-to-end encryption for real-time text messages and voice/video calls, using a custom backend without storing messages. The app will leverage **Socket.io** for real-time messaging and **WebRTC** for P2P communication in calls, ensuring secure communication with no central message storage.

## Target Audience
- **Privacy-focused users** seeking secure, encrypted messaging.
- **Organizations** requiring confidential internal communications.
- **Tech enthusiasts** preferring decentralized, open-source tools.

## Objectives
1. Provide **high-security E2EE** messaging using modern cryptographic techniques.
2. Implement **voice and video calling** using peer-to-peer WebRTC with encrypted streams.
3. Use a **custom backend** for message routing without storing any user data.
4. Seamless and responsive **UI/UX** across mobile platforms (iOS, Android).

## Key Features and Technical Requirements

### 1. End-to-End Encrypted Messaging
- **Protocol**: The app will use the **Signal Protocol** for end-to-end encryption.
  
  **How It Works:**
  - **Session setup**: Clients establish a session using a public/private key pair.
  - **Message encryption**: Messages are encrypted on the sender's device with the recipient's public key.
  - **Ephemeral messaging**: Messages are not stored on the server.

  **Technical Stack:**
  - **Libsodium**: For encryption/decryption operations.
  - **Signal Protocol**: For message encryption and key management.

### 2. Real-Time Messaging with Socket.io
- **Real-Time Communication**: Socket.io is used to establish a persistent, low-latency connection between the client and server.

  **How It Works:**
  - Clients connect using WebSockets.
  - Messages are encrypted and relayed without being stored.

  **Technical Stack:**
  - **Backend**: Node.js + Express for connections.
  - **Socket.io**: For real-time messaging.
  - **Redis**: (Optional) For horizontal scaling.

  **Security Considerations:**
  - Encrypted at both the transport layer (via HTTPS) and message layer (via E2EE).

### 3. Voice/Video Calls with WebRTC
- **WebRTC**: Used to establish peer-to-peer connections for both voice and video calls.

  **How It Works:**
  - WebRTC negotiates a direct P2P connection.
  - Calls are end-to-end encrypted.

  **Technical Stack:**
  - **WebRTC API**: For media streaming.
  - **TURN/STUN Servers**: For NAT traversal.

  **Media Encryption:**
  - WebRTC supports SRTP (Secure Real-Time Transport Protocol) for encrypted streams.

### 4. No Message Storage on Backend
- **Ephemeral Data Handling**: The backend does not persist any user messages or metadata.

  **How It Works:**
  - Messages are relayed in encrypted form between clients.
  - No data is stored on the backend.

  **Technical Stack:**
  - **Node.js** + **Socket.io** for message relaying.

## Deeper Security Considerations

1. **End-to-End Encryption**
   - **Forward Secrecy**: Each message uses a new ephemeral encryption key.
   - **Deniability**: The Signal Protocol ensures messages cannot be proven to have come from a specific user.

2. **User Authentication**
   - Each user has a unique public/private key pair.
   - Public key fingerprints for verification.

3. **Key Management**
   - **Public Keys**: Managed on the client side.
   - **Session Keys**: Used for individual message encryption.

4. **Metadata Privacy**
   - The backend does not log user identifiers.
   - No central storage of messages.

## Client-Side Implementation (React Native)

### Technology Choices
- **React Native**: For cross-platform development.
- **Libsodium**: For cryptographic operations.
- **Socket.io-client**: For real-time messaging.
- **WebRTC**: For P2P voice/video calls.

### Client Architecture

1. **Authentication & Key Management**
   - Client generates a public/private key pair.
   - Public keys are shared for communication setup.

2. **Message Handling**
   - Messages are encrypted and decrypted on the client side.
  
3. **Call Handling**
   - WebRTC APIs for peer-to-peer connections.
   - Encrypted using SRTP.

4. **Push Notifications**
   - Implement using Firebase Cloud Messaging (FCM) or Apple Push Notification Service (APNS).

## Backend Architecture

1. **Core Server Components**
   - **Node.js/Express**: For the HTTP API.
   - **Socket.io**: For real-time messaging.
   - **Redis**: For session management (if needed).

2. **WebRTC Signaling**
   - WebRTC signaling through Socket.io.
   - TURN/STUN servers for NAT traversal.

3. **Security**
   - SSL/TLS for traffic encryption.
   - Regular security testing.

## Roadmap & Timeline

1. **Phase 1 (Weeks 1-2)**: 
   - Set up backend with Socket.io for real-time messaging.
   - Implement basic message relay with secure HTTPS.

2. **Phase 2 (Weeks 3-4)**: 
   - Implement end-to-end encryption for messages using Libsodium.
   - Begin WebRTC integration for calls.

3. **Phase 3 (Weeks 5-6)**: 
   - Complete WebRTC integration for voice and video calls.
   - Implement TURN/STUN servers.

4. **Phase 4 (Weeks 7-8)**: 
   - Finalize the user interface.
   - Add push notifications for messages and calls.

5. **Phase 5 (Week 9)**: 
   - Security testing and performance optimization.
   - Prepare for production deployment.
