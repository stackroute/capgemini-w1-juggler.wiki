Objective: This micro-service triggers a message after every show of theatre ends, and ask's ticketing engine to stop showing layout for that specific slot.

Description: In this Micro-service ,we fetch the theatre-details provided by the theatre-owner from the message bus. After the end of every show slot this service pushes a message into kafka bus which is received by ticketing engine.