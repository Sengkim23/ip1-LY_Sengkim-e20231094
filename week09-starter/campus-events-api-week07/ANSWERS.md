# Answers
1. Booking has an `eventId` column because each booking belongs to one event, while one event can have many bookings. In a one-to-many (1-N) relationship, the foreign key is stored on the many side, which is Booking.

2. We keep `booked` because calculating the total seats from all bookings every time can be slower. However, it duplicates information, so the code must increase `booked` when creating a booking and decrease it when deleting a booking. These operations must use transactions to keep the data consistent.

3. `prisma migrate dev` creates migration files and applies schema changes to the development database. `prisma generate` generates Prisma Client based on the Prisma schema. Only `prisma migrate dev` changes the database structure.

4. This is called the N+1 query problem because the application runs one query to get events and another query for each event's bookings. We can use `include` to retrieve events and their bookings together:
   ```typescript
   const events = await prisma.event.findMany({
     include: {
       bookings: true,
     },
   });
   ```
   This reduces the number of database queries.

5. In the read-check-update version, both students read that only one seat is left. Both check the capacity before either updates the database, so both may successfully book the last seat. With conditional `updateMany`, the database checks the capacity and updates `booked` in one atomic operation, so only one student can book the last seat.
