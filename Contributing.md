## Tests

If possible, prefer writing a test case for whatever you add, change or fix.


## Coding Style

Always keep preserving proper indention and style consistency in mind.

### Definition
  * **Python:**
    * **Indention:** 4 spaces
    * **Style:** full PEP except max line length on judgement (E501)
  * **HTML/CSS:**
     * **Indention:** 1 tab


### Vim settings
  * **Python:** 
    ```
     foldmethod=indent tabstop=4 expandtab
     let g:syntastic_python_flake8_args='--ignore=E501'
    ```
  * **HTML/CSS:** 
    ```
    foldmethod=indent noexpandtab
    ```

## Git

