
# Change History
* 08/26/2016:  Fix the DateTime issue: Because now DateTimePicker will store the AM/PM in local language, which will cause issue:  when get the date value by new Date(picker.getDateValue()) it will cause error because the local character 
    such as 上午 can't be parsed.  So We will store the Date.getTime() as string then parse it back