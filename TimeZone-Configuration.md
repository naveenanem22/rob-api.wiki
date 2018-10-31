### While storing TimeStamp data to Database - MySQL:
Use the following lines of code under DAO with Spring JDBC Template:
`candidate.setCreatedDate(LocalDateTime.now(ZoneOffset.UTC));`
`candidate.setUpdatedDate(LocalDateTime.now(ZoneOffset.UTC));`

### While fetching TimeStamp data from Database - MySQL:
Use the following lines of code under DAO with Spring JDBC Template:
`candidate.setCreatedDate(rs.getTimestamp("cdt_created_date").toLocalDateTime());`