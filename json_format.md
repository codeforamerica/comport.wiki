# JSON Format

The incoming (i.e. source system to Comport) JSON schema for each data set follows:

## Complaints
```
{
  'data': [
    {
      'occuredDate': '2015-04-08 0:0:00',
      'officerYearsOfService': 42,
      'officerSex': None,
      'disposition': None,
      'officerIdentifier': '8W 7KN FNW',
      'residentAge': '15',
      'beat': 'Evenings',
      'shift': 'Night Beats',
      'residentRace': 'White',
      'division': 'Operational Division',
      'allegationType': 'Off-Duty Employment',
      'precinct': 'Second Precinct',
      'opaqueId': '0 AL2CH85C',
      'allegation': 'Working type of ODE prohibited by general order',
      'officerAge': '29',
      'officerRace': 'Bi-Racial',
      'residentSex': None,
      'source': 'CPCO (Formal)',
      'serviceType': 'Restraining'
    },
    {
      'occuredDate': '2014-01-03 0:0:00',
      'officerYearsOfService': 43,
      'officerSex': 'Male',
      'disposition': 'Partially Sustained',
      'officerIdentifier': '40XOKWX WX',
      'residentAge': '18',
      'beat': 'X21 Zone',
      'shift': 'C Shift',
      'residentRace': 'White ',
      'division': 'Operational Division',
      'allegationType': 'Substandard Performance',
      'precinct': 'Fourth Precinct',
      'opaqueId': 'A JVI2LFB7',
      'allegation': 'Failure to properly investigate crash',
      'officerAge': '40',
      'officerRace': 'Unknown',
      'residentSex': None,
      'source': 'CPCO (Informal)',
      'serviceType': 'Call for Service'
    }
  ]
}
```