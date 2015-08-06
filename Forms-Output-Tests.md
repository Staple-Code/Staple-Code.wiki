## Current Test Form Code

    $form = new Form('testform');
        $form->setAction('/test/form')
            ->setMethod("GET")
            ->addField(TextElement::Create('fname','First Name')
                ->setRequired()
                ->addValidator(new LengthValidator(10,5)))
            ->addField(new TextElement('lname','Last Name'))

            ->addField(TextareaElement::Create('bio','Your Biography')
                ->setRows(5)
                ->setCols(40)
                ->addValidator(new LengthValidator(5,5000)))
            ->addField(
                SelectElement::Create('birthyear','Year of Birth')
                    ->setRequired()
                    ->addOptionsArray(array('','1994','1995','1996','1997','1998','1999','2000'),true)
                    ->addValidator(new InArrayValidator(array('','1994','1995','1996','1997','1998','1999','2000')))
            )
            ->addField(RadioElement::Create('spouse','I need to add a spouse:')
                ->addButtonsArray(array('Yes','No'))
                ->setValue(1)
                ->addValidator(new EqualValidator('Yes'))
            )
            ->addField(new SubmitElement('send','Send Query'));