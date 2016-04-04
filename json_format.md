# JSON Format

The incoming (i.e. source system to Comport) JSON schema for each data set follows:

## Complaints
```
{
    'data': [
        {
            'opaqueId': 'd716e65e8efa304d7b80a36bbd55f664',
            'serviceType': 'Restraining'
            'source': 'CPCO (Formal)',
            'occuredDate': '2015-04-08 0:0:00',
            'division': 'Operational Division',
            'precinct': 'Second Precinct',
            'shift': 'Night Beats',
            'beat': 'Evenings',
            'allegationType': 'Off-Duty Employment',
            'allegation': 'Working type of ODE prohibited by general order',
            'disposition': None,
            'residentRace': 'White',
            'residentSex': None,
            'residentAge': '15',
            'officerIdentifier': '90607ab31c2114e987f7e458680a8f15',
            'officerRace': 'Bi-Racial',
            'officerSex': None,
            'officerAge': '29',
            'officerYearsOfService': 42,
        }
    ]
}
```

## Use of Force
```
{
    'data': [
        {
            'opaqueId': 'e61040650aeab567fa2ec83a89e8ff4a',
            'officerAge': '50',
            'residentHospitalized': False,
            'precinct': None,
            'useOfForceReason': 'Assaulting Citizen(s)',
            'officerSex': 'Male',
            'residentAge': '40',
            'division': None,
            'officerCondition': 'abraisons',
            'officerYearsOfService': '27',
            'residentWeaponUsed': 'Suspect - Unarmed',
            'residentSex': 'Male',
            'residentRace': 'Bi-Racial',
            'occuredTime': '',
            'residentCondition': 'redness and skin damage',
            'residentInjured': None,
            'officerRace': 'White ',
            'shift': None,
            'occuredDate': '2015-06-26 0:0:00',
            'officerForceType': 'Body Weight Leverage',
            'beat': None,
            'serviceType': None,
            'arrestMade': True,
            'arrestCharges': 'Possession of Controlled Substance',
            'officerInjured': None,
            'officerIdentifier': 'a571abbed982bb06432c995d4095ed23',
            'officerHospitalized': None,
            'disposition': 'Unfounded/Exonerated'
        }
    ]
}
```

## Officer Involved Shooting
```
{
    'data': [
        {
            'opaqueId': 'f732197d9f28d25396873573e7067629',
            'officerRace': 'White',
            'shift': 'Auto Theft Unit',
            'occuredDate': '2015-08-09 0:0:00',
            'residentCondition': 'Puncture from Tazer prong',
            'officerForceType': 'Duty Handgun',
            'precinct': 'Detective Bureau',
            'officerSex': 'Female',
            'serviceType': 'Transporting',
            'division': 'Investigative Division',
            'officerAge': '36',
            'officerCondition': 'pepper spray',
            'officerYearsOfService': 27,
            'residentWeaponUsed': 'Suspect - Unarmed',
            'beat': 'Evenings',
            'residentSex': 'Male',
            'residentAge': '26',
            'officerIdentifier': '5182b3dd18fa4e745678a2f529bf62c7',
            'residentRace': None,
            'occuredTime': '',
            'disposition': 'Sustained'
        }
    ]
}
```
