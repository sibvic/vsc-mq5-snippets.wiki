# CustomIndicator

Creates custom indicator

Translates into

    handle = iCustom(_Symbol, _Period, "::Indicators\\indicatorName", params);

# CopyBuffer

Copy buffer data

Translates into

    double buffer[count];
    if (CopyBuffer(indicator_handle, buffer_num, start_pos_or_time, count, buffer) == count)
    {
    }