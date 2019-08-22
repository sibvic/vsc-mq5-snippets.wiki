# General purpose snippets

## IndicatorRelease

Release the indicator

Translates into

    IndicatorRelease(indicator_handle);

## OnInit

Insert OnInit function

Translates into

    string IndicatorName;
    string IndicatorObjPrefix;

    string GenerateIndicatorName(const string target)
    {
       string name = target;
       return name;
    }

    int OnInit(void)
    {
       IndicatorName = GenerateIndicatorName("Name");
       IndicatorObjPrefix = "__" + IndicatorName + "__";
       IndicatorSetString(INDICATOR_SHORTNAME, IndicatorName);
       IndicatorSetInteger(INDICATOR_DIGITS, Digits());
       return INIT_SUCCEEDED;//INIT_FAILED
    }

## OnCalculate

Insert OnCalculate function

Translates into

    int OnCalculate(const int rates_total,       // size of input time series
                    const int prev_calculated,   // number of handled bars at the previous call
                    const datetime& time{},      // Time array
                    const double& open[],        // Open array
                    const double& high[],        // High array
                    const double& low[],         // Low array
                    const double& close[],       // Close array
                    const long& tick_volume[],   // Tick Volume array
                    const long& volume[],        // Real Volume array
                    const int& spread[]          // Spread array
    )
    {
       for (int pos = prev_calculated; pos < rates_total; ++pos)
       {
      
       }
       return rates_total;
    }

## OnDeinit

Insert OnDeinit function

Translates into

    void OnDeinit(const int reason)
    {
       ObjectsDeleteAll(0, IndicatorObjPrefix);
    }