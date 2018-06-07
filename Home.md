# Project Week 1

```{r, echo=TRUE}
maindata<-read.table(file = "household_power_consumption.txt",sep = ";",header=TRUE)
maindata$Date<-as.Date(maindata$Date,format = "%d/%m/%Y")
datetime <- as.POSIXct(paste(maindata$Date, maindata$Time), format="%Y-%m-%d %H:%M:%S")
maindata$datetime = datetime
smaindata <-subset(maindata, datetime >= "2007-02-01 00:00:00" & datetime<= "2007-02-02 23:59:00")
smaindata$Global_active_power <- as.numeric(levels(smaindata$Global_active_power))[smaindata$Global_active_power]
smaindata$Sub_metering_1 <- as.numeric(levels(smaindata$Sub_metering_1))[smaindata$Sub_metering_1]
smaindata$Sub_metering_2 <- as.numeric(levels(smaindata$Sub_metering_2))[smaindata$Sub_metering_2]
smaindata$Sub_metering_3 <- as.numeric(levels(smaindata$Sub_metering_3))[smaindata$Sub_metering_3]
smaindata$Global_reactive_power <- as.numeric(levels(smaindata$Global_reactive_power))[smaindata$Global_reactive_power]
smaindata$Voltage <- as.numeric(levels(smaindata$Voltage))[smaindata$Voltage]

```
### Plot 1
```{r, echo=TRUE}
head(maindata)

hist(smaindata$Global_active_power, main = "Global Active Power", xlab = "Global Active Power (kilowats)", col = "red")
```
![](https://github.com/Evitcartta/ExData_Plotting1/blob/ca8567eb1c9c92880e04a593c8b81a3fdbe7cc75/figure/Plot1.png)
### Plot 2

```{r, echo=TRUE}
plot(Global_active_power ~ datetime, smaindata, type = "l", xlab = "", ylab = "Global Active Power (kilowats)")

```
![](https://github.com/Evitcartta/ExData_Plotting1/blob/ca8567eb1c9c92880e04a593c8b81a3fdbe7cc75/figure/plot%202.png)
### Plot 3
```{r, echo=TRUE}
with(smaindata, plot(Sub_metering_1 ~ datetime, type ="l", xlab = "", ylab ="Energy sub metering"))
with(smaindata, lines(Sub_metering_2 ~ datetime, type ="l", col = "red"))
with(smaindata, lines(Sub_metering_3 ~ datetime, type ="l", col = "blue"))
legend("topright", col = c("black","red","blue"), pch= "__", legend = c("Sub_metering_1", "Sub_metering_2", "Sub_metering_3"))

```
![](https://github.com/Evitcartta/ExData_Plotting1/blob/ca8567eb1c9c92880e04a593c8b81a3fdbe7cc75/figure/Plot%203.png)
### Plot 4
```{r, echo=TRUE}
png(filename = "Plot 4.png")
par(mfrow = c(2,2))
plot(Global_active_power ~ datetime, smaindata, type = "l", xlab = "", ylab = "Global Active Power (kilowats)")
plot(Voltage ~ datetime, smaindata, type ="l", ylab ="Voltage")
with(smaindata, plot(Sub_metering_1 ~ datetime, type ="l", xlab = "", ylab ="Energy sub metering"))
with(smaindata, lines(Sub_metering_2 ~ datetime, type ="l", col = "red"))
with(smaindata, lines(Sub_metering_3 ~ datetime, type ="l", col = "blue"))
legend("topright", col = c("black","red","blue"), pch= "__", legend = c("Sub_metering_1", "Sub_metering_2", "Sub_metering_3"))
plot(Global_reactive_power ~ datetime, smaindata, type="l")

```

![](https://github.com/Evitcartta/ExData_Plotting1/blob/ca8567eb1c9c92880e04a593c8b81a3fdbe7cc75/figure/Plot%204.png)
