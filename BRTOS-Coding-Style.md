Padronização de estilo de código para contribuições com código para o projeto BRTOS (Coding style standard for contributing code to BRTOS project)

1) Documentação deve seguir o estilo/formato Doxygen (documentation must follow Doxygen style/format)

Example:

    /*****************************************************************************************//**
    * \fn INT8U DelayTask(INT16U time)
    * \brief Wait for a specified period.
    *  A task that calling this function will be suspended for a certain time.
    *  When this time is reached the task back to ready state.
    * \param time Time in ticks to delay. System default = 1ms. The user can change the time value.
    * \return OK Success
    * \return IRQ_PEND_ERR - Can not use block priority function from interrupt handler code
    *********************************************************************************************/
    INT8U DelayTask(INT16U time);

2) TBD