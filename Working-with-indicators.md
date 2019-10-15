## CustomIndicator

Creates custom indicator

Translates into

    handle = iCustom(_Symbol, _Period, "::Indicators\\indicatorName", params);

## IndicatorReleaseClipboard, IndicatorRelease

Releases the indicator handle.

Translates into

    IndicatorRelease(indicator_handle);

## CopyBuffer

Copy buffer data

Translates into

    double buffer[count];
    if (CopyBuffer(indicator_handle, buffer_num, start_pos_or_time, count, buffer) == count)
    {
    }

## stochasticMT5

Create stochastic indicator.

Translates into

    handle = iStochastic(_Symbol, _Period, stoch_k, stoch_d, stoch_slowing, |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|, |STO_LOWHIGH,STO_CLOSECLOSE|);

## atrMT5

Create ATR indicator.

Translates into

    handle = iATR(_Symbol, _Period, length);

## adxMT5

Create ADX indicator.

Translates into

    handle = iADX(_Symbol, _Period, adx_period);

## averagesMT5

Creates averages indicator.

Translates into

    handle = iMA(_Symbol, _Period, ma_period, ma_shift, |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## StochasticOutput

Lookup for the stochastic output stream.

Translates into

    |MAIN_LINE,SIGNAL_LINE|