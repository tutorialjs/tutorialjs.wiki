Welcome to the tutorialjs wiki!

# How to initialize tutorial.js

    new Tutorial({
        steps: [
            {
                highlight: '#div',
                text: 'Tutorialtext for this step'
            }
        ],
        debug: true,
        buttons: {
            close: 'Close',
            next: 'Next',
            previous: 'Back'
        }
    })