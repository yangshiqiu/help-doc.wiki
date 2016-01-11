ERROR	plugin	postgresql-store	XUE	Query Failed	{
 "message": "column \"_name_of_person_receiving_complaint\" of relation \"sys_case\" does not exist",
 "err": {
  "name": "error",
  "length": 146,
  "severity": "ERROR",
  "code": "42703",
  "position": "267",
  "file": "analyze.c",
  "line": "1997",
  "routine": "transformUpdateStmt"
 },

problem could relate to field naming, cap letter not allowed for the first letter of name