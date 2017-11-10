logics.yaml
```
zeitberechnung:
    filename: zeit.py
    crontab:
      - init
      - '* * * *'
```
Item-Definition: zeit.yaml
```
%YAML 1.1
---
month:
    since:
        year:
            type: num
            dbstr:
                type: str
                eval_trigger: month.since.year
                eval: str(sh.month.since.year()) + 'm'

    until:
        year:
            type: num
            dbstr:
                type: str
                eval_trigger: month.until.year
                eval: str(sh.month.until.year()) + 'm'

week:
    since:
        month:
            type: num
        year:
            type: num
    until:
        month:
            type: num
        year:
            type: num

day:
    since:
        week:
            type: num
            dbstr:
                type: str
                eval_trigger: day.since.week
                eval: str(sh.day.since.week()) + 'd'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: day.since.month
                eval: str(sh.day.since.month()) + 'd'
        year:
            type: num
            dbstr:
                type: str
                eval_trigger: day.since.year
                eval: str(sh.day.since.year()) + 'd'

    until:
        week:
            type: num
            dbstr:
                type: str
                eval_trigger: day.since.week
                eval: str(sh.day.since.week()) + 'd'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: day.until.month
                eval: str(sh.day.until.month()) + 'd'

        year:
            type: num
            dbstr:
                type: str
                eval_trigger: day.until.year
                eval: str(sh.day.until.year()) + 'd'

hour:
    since:
        midnight:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.since.midnight
                eval: str(sh.hour.since.midnight()) + 'h'

        week:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.since.week
                eval: str(sh.hour.since.week()) + 'h'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.since.month
                eval: str(sh.hour.since.month()) + 'h'

        year:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.since.year
                eval: str(sh.hour.since.year()) + 'h'

    until:
        midnight:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.until.midnight
                eval: str(sh.hour.until.midnight()) + 'h'

        week:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.until.week
                eval: str(sh.hour.until.week()) + 'h'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.until.month
                eval: str(sh.hour.until.month()) + 'h'

        year:
            type: num
            dbstr:
                type: str
                eval_trigger: hour.until.year
                eval: str(sh.hour.until.year()) + 'h'

minute:
    since:
        hour:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.since.hour
                eval: str(sh.minute.since.hour()) + 'i'

        midnight:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.since.midnight
                eval: str(sh.minute.since.midnight()) + 'i'

        week:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.since.week
                eval: str(sh.minute.since.week()) + 'i'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.since.month
                eval: str(sh.minute.since.month()) + 'i'

        year:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.since.year
                eval: str(sh.minute.since.year()) + 'i'

    until:
        hour:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.until.hour
                eval: str(sh.minute.until.hour()) + 'i'

        midnight:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.until.midnight
                eval: str(sh.minute.until.midnight()) + 'i'

        week:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.until.week
                eval: str(sh.minute.until.week()) + 'i'

        month:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.until.month
                eval: str(sh.minute.until.month()) + 'i'

        year:
            type: num
            dbstr:
                type: str
                eval_trigger: minute.until.year
                eval: str(sh.minute.until.year()) + 'i'

second:
    since:
        minute:
            type: num

        hour:
            type: num

        midnight:
            type: num

        week:
            type: num

        month:
            type: num

        year:
            type: num

    until:

        minute:
            type: num

        hour:
            type: num

        midnight:
            type: num

        week:
            type: num

        month:
            type: num

        year:
type: num
```

Logik: /logics/zeit.py
```
#/logics/zeit.py
#!/usr/bin/env python3

sh_now = sh.now()
debug = False

# Funktionen                    

#def leap_year(year):
#    if (year % 400 == 0) or ((year % 4 == 0) and not (year % 100 == 0)):
#        return True
#    else:
#        return False

def days_of_month(month, year):
    if month in [1, 3, 5, 7, 8, 10, 12]:
        days = 31
    elif month in [4, 6, 9, 11]:
        days = 30
    elif (year % 400 == 0) or ((year % 4 == 0) and not (year % 100 == 0)):  #Schaltjahr
        days = 29
    else:
        days = 28
    return days

def days_of_year(year):
    period_end = datetime.datetime(year,12,31)
    days_of_year = (period_end - datetime.datetime(period_end.year, 1, 1)).days + 1
    return(days_of_year)
```